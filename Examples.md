# MidiEngine

````c++
#include "machine.h"
#include "plaits/dsp/engine/virtual_analog_engine.h"
#include "plaits/dsp/envelope.h"
#include "stmlib/algorithms/voice_allocator.h"

using namespace machine;

struct PolyVAEngine : public machine::MidiEngine
{
    uint8_t buffer[16384];
    stmlib::BufferAllocator buffAllocator;

    plaits::VirtualAnalogEngine voice[6];
    plaits::EngineParameters parameters[LEN_OF(voice)];
    plaits::LPGEnvelope lpg[LEN_OF(voice)];
    bool enveloped[LEN_OF(voice)] = {};

    stmlib::VoiceAllocator<LEN_OF(voice)> allocator;

    float timbre;
    float morph;
    float harmonics;
    float pitch;

    float decay = 0.5f;
    float hf = 1.f;

    float out[machine::FRAME_BUFFER_SIZE];
    float aux[machine::FRAME_BUFFER_SIZE];

    float bufferOut[machine::FRAME_BUFFER_SIZE];
    float bufferAux[machine::FRAME_BUFFER_SIZE];

    PolyVAEngine()
    {
        allocator.Init();
        allocator.set_size(LEN_OF(voice));
        param[0].init_v_oct("Pitch", &pitch);
        param[1].init("Timbre", &timbre);
        param[2].init("Morph", &morph);
        param[3].init("Harmonics", &harmonics);
        param[4].init("Decay", &decay, decay);

        memset(buffer, 0, sizeof(buffer));
        buffAllocator.Init(buffer, 16384);

        for (size_t i = 0; i < LEN_OF(voice); i++)
        {
            lpg[i].Init();
            voice[i].Init(&buffAllocator);
        }
    }

    void process(const machine::ControlFrame &frame, OutputFrame &of) override
    {
        std::fill_n(bufferOut, FRAME_BUFFER_SIZE, 0);
        std::fill_n(bufferAux, FRAME_BUFFER_SIZE, 0);

        const float short_decay = (200.0f * FRAME_BUFFER_SIZE) / SAMPLE_RATE *
                                  stmlib::SemitonesToRatio(-96.0f * decay);

        const float decay_tail = (20.0f * FRAME_BUFFER_SIZE) / SAMPLE_RATE *
                                     stmlib::SemitonesToRatio(-72.0f * decay + 12.0f * hf) -
                                 short_decay;

        for (size_t i = 0; i < LEN_OF(voice); i++)
        {
            auto p = parameters[i];
            p.note += pitch * 12.f;
            p.timbre = timbre;
            p.morph = morph;
            p.harmonics = harmonics;

            voice[i].Render(p, out, aux, FRAME_BUFFER_SIZE, &enveloped[i]);

            lpg[i].ProcessPing(0.5f, short_decay, decay_tail, hf);

            for (int s = 0; s < FRAME_BUFFER_SIZE; s++)
            {
                bufferOut[s] += (out[s] * lpg[i].gain());
                bufferAux[s] += (aux[s] * lpg[i].gain());
            }

            parameters[i].trigger = plaits::TriggerState::TRIGGER_LOW;
        }

        of.push(bufferOut, FRAME_BUFFER_SIZE);
    }

    void OnMidiNote(uint8_t key, uint8_t velocity) override // NoteOff: velocity == 0
    {
        if (velocity > 0)
        {
            auto ni = allocator.NoteOn(key);
            parameters[ni].trigger = plaits::TriggerState::TRIGGER_RISING_EDGE;
            parameters[ni].note = key;
            parameters[ni].accent = velocity > 100;

            lpg[ni].Trigger();
        }
        else
        {
            allocator.NoteOff(key);
        }
    }

    void OnMidiPitchbend(int16_t pitch) override
    {
    }

    void OnMidiCC(uint8_t ccc, uint8_t value) override
    {
    }
};

static void init_midi_engine()
{
    machine::add<PolyVAEngine>("MIDI", "Virt.Analog");
}
````