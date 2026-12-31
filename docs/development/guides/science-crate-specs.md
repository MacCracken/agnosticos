# Science Crate Scaffolding Specs

> **Fossil notice (2026-05-06)**: This document is a Rust-era scaffolding spec from before the 2026-04-04 Cyrius pivot ([ADR-008](../../adr/adr-008-cyrius-as-sovereign-systems-language.md)). All references to `Cargo.toml`, `MSRV 1.89`, `criterion`, `cargo-tarpaulin`, `cargo test`, `cargo clippy`, `crates.io`, `rust-toolchain.toml`, `deny.toml`, `codecov.yml` are **historical**. Current scaffolding is Cyrius-native: `cyrius.cyml` manifest, `cyrius build`/`cyrius test`/`cyrius bench`, `.tcyr` test files, no third-party registry. Only some of the crates below have since been ported to Cyrius — goonj, naad, svara, shravan and mabda carry a `cyrius.cyml` (checked 2026-09-27); kimiya and tanmatra are local but still Rust, and pavan, dravya, falak, badal, jyotish, tara, bodh, sangha, jivanu and hisab-mimamsa are GitHub-only Rust-era repos. See [`planning/shared-crates.md`](../planning/shared-crates.md) and the [`docs/applications/`](../../applications/) registries for current versions. Domain content (modules, physics, math) below remains useful as reference; toolchain content is preserved as a dated snapshot only.
>
> Paste the relevant section into a fresh Claude session in each repo directory.
> All directories already created with full structure (src/, tests/, benches/, examples/, scripts/, docs/, .github/workflows/).
> Tell the agent: "Scaffold this crate. Use the P(-1) development loop from CLAUDE.md. All implementations must use REAL physics — no todo!() or unimplemented!()."

---

## Common Pattern (all crates)

- **Edition**: 2024 | **MSRV**: 1.89 | **License**: GPL-3.0
- **Core deps**: hisab = "0.24", serde = { version = "1", features = ["derive"] }, thiserror = "2", tracing = "0.1"
- **Optional**: tracing-subscriber = { version = "0.3", features = ["env-filter", "fmt"], optional = true }
- **Dev deps**: criterion = { version = "0.5", features = ["html_reports"] }, serde_json = "1"
- **Features**: default = [], logging = ["dep:tracing-subscriber"]
- **Files needed**: Cargo.toml, VERSION (0.1.0), src/lib.rs, src/error.rs, src/*.rs (domain modules), tests/integration.rs, benches/benchmarks.rs, examples/basic.rs, README.md, CHANGELOG.md, CLAUDE.md (P(-1) loop + dev loop + key principles + DO NOTs), CONTRIBUTING.md, SECURITY.md, CODE_OF_CONDUCT.md, LICENSE, Makefile (check/fmt/clippy/test/audit/deny/bench/coverage/build/doc/clean), scripts/bench-history.sh, scripts/version-bump.sh, .github/workflows/ci.yml (7 jobs: check, security, deny, test×2, msrv, coverage, doc), .github/workflows/release.yml (VERSION/Cargo.toml/tag match, crates.io publish, GitHub release), rust-toolchain.toml, deny.toml, codecov.yml, .gitignore, docs/architecture/overview.md, docs/development/roadmap.md
- **Quality**: #[non_exhaustive] on enums, #[must_use] on pure fns, #[inline] on hot paths, zero unwrap/panic in library, real physics with real tests

---

## 1. goonj (Hindi/Urdu: echo, resonance) — Acoustics

**Domain**: Sound propagation, room simulation, wave physics, impulse responses

**Modules**:
- `error.rs` — GoonjError: InvalidGeometry, InvalidMaterial, InvalidFrequency, PropagationFailed, ComputationError
- `material.rs` — AcousticMaterial { absorption_coefficients: [f32; 6] (125Hz–4kHz), scattering }. Presets: concrete, carpet, glass, wood, curtain, drywall, tile
- `propagation.rs` — speed_of_sound(temp) = 331.3 + 0.606*T, inverse_square_law, atmospheric_absorption, doppler_shift
- `room.rs` — Wall, RoomGeometry, AcousticRoom. shoebox() constructor. volume(), surface_area()
- `impulse.rs` — ImpulseResponse, sabine_rt60 = 0.161*V/A, eyring_rt60, energy_decay_curve
- `ray.rs` — AcousticRay, RayHit, reflect_ray (specular + absorption), ray_wall_intersection
- `diffraction.rs` — occlusion_check, edge_diffraction_loss (simplified UTD)
- `resonance.rs` — room_modes, axial_modes, schroeder_frequency = 2000*√(RT60/V)

**Key tests**: speed at 20°C ≈ 343.4 m/s, shoebox RT60 matches Sabine, 5m room first mode ≈ 34.3 Hz
**Consumers**: dhvani (impulse responses for convolution reverb), shruti (room simulation), kiran/joshua (game audio), aethersafha (spatial audio)

---

## 2. pavan (Sanskrit: wind) — Aerodynamics

**Domain**: Lift, drag, airflow, airfoils, boundary layers, atmosphere

**Modules**:
- `error.rs` — PavanError: InvalidAngle, InvalidAltitude, InvalidVelocity, InvalidGeometry, ComputationError
- `atmosphere.rs` — ISA model: T = 288.15 - 0.0065*h, barometric pressure, density from ideal gas. SEA_LEVEL_TEMP=288.15, P=101325, ρ=1.225. dynamic_pressure = 0.5*ρ*V², mach_number, speed_of_sound = √(1.4*287.058*T)
- `airfoil.rs` — NACA 4-digit generation: camber, thickness distribution yt = 5t*(0.2969√x - 0.1260x - 0.3516x² + 0.2843x³ - 0.1015x⁴)
- `coefficients.rs` — Cl = 2π*sin(α) (thin airfoil), Cd = Cd0 + Cl²/(π*e*AR), moment coefficient
- `forces.rs` — lift, drag from q*S*C, Reynolds = ρVL/μ, AeroForce struct
- `boundary.rs` — Blasius thickness = 5x/√Re, transition Re ≈ 500,000, turbulent thickness
- `wind.rs` — WindField, logarithmic wind profile, WindGust
- `vehicle.rs` — AeroBody, compute net aerodynamic force vector

**Key tests**: sea level ρ = 1.225, Cl at 5° ≈ 0.548, Earth escape velocity (cross-check with falak)
**Consumers**: kiran/joshua (flight, projectiles, wind), impetus (aero forces), badal (atmospheric feed)
**Optional dep**: pravash (cfd feature for CFD coupling)

---

## 3. dravya (Sanskrit: substance) — Material Science

**Domain**: Stress, strain, elasticity, fracture, deformation, fatigue

**Modules**:
- `error.rs` — DravyaError: InvalidMaterial, InvalidStress, InvalidStrain, YieldExceeded, ComputationError
- `material.rs` — Material { youngs_modulus, poisson_ratio, yield_strength, density, thermal_expansion }. Presets: steel(200e9,0.30,250e6,7850), aluminum(69e9,0.33,276e6,2700), copper, titanium, glass, rubber, concrete, wood_oak, carbon_fiber
- `stress.rs` — StressTensor [f64;6] symmetric, principal_stresses, von_mises = √((σ1-σ2)²+(σ2-σ3)²+(σ1-σ3)²)/√2, max_shear, hydrostatic
- `strain.rs` — StrainTensor, engineering_strain = (L-L0)/L0, true_strain = ln(L/L0), volumetric
- `elastic.rs` — Hooke σ=Eε, bulk_modulus = E/(3(1-2ν)), shear_modulus = E/(2(1+ν)), Lamé parameters
- `yield_criteria.rs` — von_mises_check, tresca_check, safety_factor
- `beam.rs` — cantilever_deflection = FL³/(3EI), simply_supported = FL³/(48EI), bending_stress = My/I, moment_of_inertia (rect, circle, I-beam)
- `fatigue.rs` — Basquin's law, Miner's rule cumulative damage, endurance_limit ≈ 0.5*σ_ultimate

**Key tests**: uniaxial von_mises = applied stress, steel bulk modulus ≈ 167 GPa
**Consumers**: impetus (collision materials), soorat (PBR from physical props), kiran/joshua (destructible environments), ushma (thermal expansion)

---

## 4. kimiya (Arabic: alchemy) — Chemistry

**Domain**: Elements, molecules, reactions, kinetics, gas laws, solutions

**Modules**:
- `error.rs` — KimiyaError: InvalidElement, InvalidReaction, InvalidConcentration, InvalidTemperature, ComputationError
- `element.rs` — Element { atomic_number, symbol, name, atomic_mass, electronegativity, category }. First 36 elements with REAL data (H=1.008 through Kr=83.80). ElementCategory enum
- `molecule.rs` — Molecule { atoms }, molecular_weight, Bond enum, formula_string. H2O=18.015, CO2=44.01
- `reaction.rs` — Reaction, is_balanced, gibbs_free_energy ΔG=ΔH-TΔS, equilibrium_constant K=exp(-ΔG/RT)
- `kinetics.rs` — arrhenius k=A*exp(-Ea/RT), half_life = ln2/k. R=8.314 J/(mol·K)
- `gas.rs` — ideal_gas PV=nRT, van_der_waals, partial_pressure, gas_density = PM/(RT). 1 mol at STP ≈ 22.4 L
- `solution.rs` — molarity, molality, dilution M1V1=M2V2, pH=-log10([H+]), Henderson-Hasselbalch
- `thermo.rs` — q=mcΔT, Hess's law, WATER_SPECIFIC_HEAT=4.184 J/(g·°C). 1kg water +1°C = 4184 J

**Key tests**: water MW=18.015, pure water pH≈7, ideal gas at STP, Avogadro=6.022e23
**Consumers**: ushma (thermochemistry), bijli (electrochemistry), joshua (chemistry sim), dravya (material composition)

---

## 5. falak (Arabic/Persian: celestial sphere) — Orbital Mechanics

**Domain**: N-body simulation, Keplerian orbits, transfers, tidal forces

**Modules**:
- `error.rs` — FalakError: InvalidOrbit, InvalidBody, InvalidTime, IntegrationFailed, ComputationError
- `constants.rs` — G=6.674e-11, AU=1.496e11, SOLAR_MASS=1.989e30, EARTH_MASS=5.972e24, EARTH_MU=3.986e14, SUN_MU=1.327e20, planetary masses
- `kepler.rs` — OrbitalElements { a, e, i, Ω, ω, ν }, period T=2π√(a³/μ), vis-viva v²=μ(2/r-1/a), circular_velocity=√(μ/r)
- `nbody.rs` — Body { mass, position, velocity }, gravitational_acceleration, Verlet integration, RK4 integration
- `transfer.rs` — Hohmann Δv, transfer time, escape_velocity=√(2μ/r)
- `tidal.rs` — tidal_acceleration=2GMd/r³, Roche limit
- `time.rs` — JulianDate, julian_day_number, j2000_centuries. J2000.0 = JD 2451545.0

**Key tests**: Earth period ≈ 365.25 days, escape velocity ≈ 11.2 km/s, energy conservation over 1000 Verlet steps
**Consumers**: jyotish (planetary positions), joshua (space sim), kiran (space games), bhava v3 (galactic dynamics)

---

## 6. badal (Hindi/Urdu: cloud) — Weather / Atmospheric

**Domain**: Pressure systems, moisture, clouds, wind, atmospheric stability

**Modules**:
- `error.rs` — BadalError: InvalidTemperature, InvalidPressure, InvalidHumidity, InvalidAltitude, ComputationError
- `atmosphere.rs` — AtmosphericState, ISA T=288.15-0.0065h, barometric pressure, density=P/(287.058*T), dew_point
- `pressure.rs` — barometric_formula, pressure_gradient_force, geostrophic_wind, sea_level_correction
- `moisture.rs` — saturation_vapor_pressure (Magnus-Tetens: 611.2*exp(17.67T/(T+243.5))), mixing_ratio, relative_humidity, wet_bulb, heat_index
- `cloud.rs` — CloudType enum (10 types), cloud_base_altitude = (T-Td)/8*1000, lifting_condensation_level
- `wind.rs` — Ω=7.292e-5, coriolis f=2Ω*sin(φ), wind_chill (NWS formula), beaufort_scale (0-12)
- `stability.rs` — DRY_ADIABATIC=9.8°C/km, MOIST≈6°C/km, StabilityClass, CAPE, lifted_index

**Key tests**: sea level 288.15K/101325Pa/1.225ρ, saturation VP at 20°C ≈ 2338 Pa, coriolis at 45° ≈ 1.03e-4
**Consumers**: kiran/joshua (game weather), bhava 1.5 (planetary conditions → personality), pavan (atmospheric feed), goonj (temperature → speed of sound)
**Optional deps**: ushma (thermo feature), pravash (fluids feature)

---

## 7. jyotish (Sanskrit: light/astrology) — Computational Astrology

**Domain**: Zodiac, planets, houses, aspects, nakshatras, natal charts

**Modules**:
- `error.rs` — JyotishError: InvalidDegree, InvalidDate, InvalidLocation, InvalidPlanet, ComputationError
- `zodiac.rs` — ZodiacSign (12), Element (Fire/Earth/Air/Water), Modality (Cardinal/Fixed/Mutable), from_longitude (0-30°=Aries, etc.), ruling_planet
- `planet.rs` — Planet enum (Sun through Chiron, 13 total), PlanetaryPosition { longitude, latitude, speed, retrograde }
- `house.rs` — HouseSystem (WholeSign/Equal/Placidus), calculate_houses, house_of_planet
- `aspect.rs` — AspectKind (Conjunction 0°, Sextile 60°, Square 90°, Trine 120°, Opposition 180°, Quincunx 150°), find_aspects with orbs (conj±8°, trine±8°, square±7°, sextile±6°, quincunx±3°)
- `nakshatra.rs` — 27 Nakshatras (Ashwini–Revati), 13.333° each, Guna (Sattva/Rajas/Tamas), Motivation (Dharma/Artha/Kama/Moksha)
- `chart.rs` — NatalChart, ChartInput { year, month, day, hour, lat, lon }, from_positions()
- `dignity.rs` — Domicile/Exaltation/Detriment/Fall/Peregrine, lookup table (Sun rules Leo, exalted Aries 19°, etc.)

**Key tests**: 45°=Taurus, 0°=Ashwini, 14°=Bharani, Sun domicile Leo, 0° and 120° are trine
**Consumers**: bhava v2.0 (zodiac manifestation), joshua (NPC natal charts), kiran (procedural characters)
**Optional dep**: falak (orbital feature for precise planetary positions)

---

## 8. tara (Sanskrit: star) — Stellar Catalog & Galactic Structure

**Domain**: Fixed stars, coordinate transforms, precession, constellations, galactic structure

**Modules**:
- `error.rs` — TaraError: InvalidCoordinate, InvalidMagnitude, InvalidEpoch, StarNotFound, ComputationError
- `star.rs` — FixedStar { name, constellation, ra_deg, dec_deg, magnitude, spectral_type, ecliptic_lon, ecliptic_lat }. 30-star catalog with REAL data: Sirius(RA=101.29°,Dec=-16.72°,mag=-1.46), Vega(279.23°,38.78°,0.03), Polaris(37.95°,89.26°,1.98), etc.
- `coords.rs` — OBLIQUITY_J2000=23.4393°, equatorial↔ecliptic, equatorial↔galactic transforms. GALACTIC_NORTH: RA=192.85°, Dec=27.13°
- `precession.rs` — 50.29 arcsec/year, precess_equatorial, precess_ecliptic_longitude. 72 years ≈ 1°
- `constellation.rs` — 88 IAU Constellation enum, Display impl
- `galaxy.rs` — SOLAR_DISTANCE_FROM_CENTER=26,000 ly, MILKY_WAY_DIAMETER=100,000 ly, GalacticPosition
- `magnitude.rs` — apparent_to_absolute M=m-5log10(d/10), Pogson ratio 2.512, luminosity. 5 mag diff = 100x brightness

**Key tests**: coordinate roundtrips, Sirius ecliptic lon ≈ 104°, 72yr precession ≈ 1°, Pogson 5 mag = 100x
**Consumers**: jyotish (fixed star positions), bhava v2/v3 (star archetypes, galactic scales), joshua (star maps), soorat (star rendering)

---

## 9. naad (Sanskrit: primordial sound/vibration) — Synthesis

**Domain**: Oscillators, filters, envelopes, modulation, wavetables, effects, signal generation

**Modules**:
- `error.rs` — NaadError: InvalidFrequency, InvalidSampleRate, InvalidParameter, BufferOverflow, ComputationError
- `oscillator.rs` — Waveform enum (Sine, Saw, Square, Triangle, Pulse, Noise/White/Pink/Brown). Oscillator { frequency, phase, sample_rate }. Band-limited variants (PolyBLEP for saw/square to avoid aliasing). phase_increment = freq/sample_rate, next_sample(), fill_buffer(&mut [f32])
- `wavetable.rs` — Wavetable { samples: Vec<f32> }, WavetableOscillator with linear/cubic interpolation. from_harmonics() constructor. Morphing between tables (crossfade position 0.0–1.0)
- `envelope.rs` — ADSR { attack, decay, sustain, release } (times in seconds, sustain 0.0–1.0). EnvelopeState enum (Idle/Attack/Decay/Sustain/Release). gate_on(), gate_off(), next_value(). Linear + exponential curves. Multi-stage envelope (arbitrary number of segments)
- `filter.rs` — FilterType enum (LowPass, HighPass, BandPass, Notch, AllPass, LowShelf, HighShelf, Peak). BiquadFilter from Audio EQ Cookbook (Robert Bristow-Johnson). coefficients from frequency + Q + gain. process_sample(). Resonance (Q 0.1–30.0). StateVariableFilter (simultaneous LP/HP/BP/Notch outputs)
- `modulation.rs` — LFO (low-frequency oscillator, reuses Oscillator with sub-20Hz range). ModMatrix { sources, destinations, amounts }. FM synthesis: carrier + modulator with index. Ring modulation. AM synthesis
- `delay.rs` — DelayLine { buffer, write_pos, delay_samples }. Fractional delay (linear interpolation). Comb filter (feedforward + feedback). Allpass delay
- `effects.rs` — Chorus (multi-tap modulated delay), Flanger (short modulated delay with feedback), Phaser (cascade of allpass filters), Distortion (soft clip tanh, hard clip, wavefold). WetDry mix 0.0–1.0
- `noise.rs` — white_noise (uniform → gaussian via Box-Muller), pink_noise (Voss-McCartney algorithm), brown_noise (integrated white). Noise density: pink = -3dB/octave, brown = -6dB/octave
- `tuning.rs` — equal_temperament_freq(note, a4_hz=440.0) = a4 * 2^((note-69)/12). midi_to_freq, freq_to_midi. Cent calculations. Custom tuning tables (just intonation, Pythagorean, meantone)

**Optional dep**: goonj (acoustics feature — room modes, RT60, propagation constants, speed of sound. naad uses goonj's physics instead of reimplementing acoustic math)

**Key tests**: sine at 440Hz produces correct period (sample_rate/440 samples), ADSR sustain level holds steady, biquad LP at cutoff = -3dB, PolyBLEP saw has no aliasing above Nyquist, equal temperament A4=440 C4≈261.63 E4≈329.63, pink noise slope ≈ -3dB/octave over 4+ octaves
**Consumers**: dhvani (synthesis engine, instrument voices, effects chain), svara (formant/vocal synthesis foundation)

---

## 10. svara (Sanskrit: voice/tone/musical note) — Formant & Vocal Synthesis

**Domain**: Vocal tract modeling, formant synthesis, phoneme generation, prosody, speech production

**Depends on**: naad (oscillators for glottal source, filters for vocal tract resonances, envelopes for articulation)

**Modules**:
- `error.rs` — SvaraError: InvalidFormant, InvalidPhoneme, InvalidPitch, InvalidDuration, ArticulationFailed, ComputationError
- `glottal.rs` — GlottalSource using naad oscillators. Rosenberg glottal pulse model. LF model (Liljencrants-Fant): open phase + return phase + closed phase. Parameters: fundamental frequency (f0), open quotient (0.4–0.7), speed quotient, spectral tilt. Jitter (f0 perturbation ±1–2%) and shimmer (amplitude perturbation) for naturalness. Breathiness control (mix glottal pulse with naad noise)
- `formant.rs` — Formant { frequency, bandwidth, amplitude }. FormantFilter (cascade of naad BiquadFilters tuned to formant frequencies). VowelTarget with F1–F5 values. Presets from Peterson & Barney (1952): /a/ F1=730 F2=1090 F3=2440, /i/ F1=270 F2=2290 F3=3010, /u/ F1=300 F2=870 F3=2240, /e/ F1=530 F2=1840 F3=2480, /o/ F1=570 F2=840 F3=2410. Formant transitions (interpolate between targets over time)
- `tract.rs` — VocalTract { formants: Vec<Formant>, nasal_coupling, lip_radiation }. Kelly-Lochbaum tube model (area function → reflection coefficients). Tract sections (pharynx, oral, nasal). Lip radiation filter (first-order high-shelf via naad). Nasal coupling with anti-formant (nasal zero). synthesize(glottal_source, duration) → Vec<f32>
- `phoneme.rs` — Phoneme enum (IPA subset: 24 consonants + 15 vowels + diphthongs, covers English + major world languages). PhonemeClass enum (Plosive, Fricative, Nasal, Approximant, Vowel, Diphthong). Articulation parameters per phoneme: voicing, place, manner, formant targets, duration range. Consonant synthesis: fricatives (filtered naad noise), plosives (burst + aspiration), nasals (nasal tract coupling), approximants (formant glide)
- `prosody.rs` — ProsodyContour { f0_points, duration_points, amplitude_points }. Intonation patterns: declarative (falling), interrogative (rising), continuation (rise-fall). Stress markers (primary, secondary, unstressed) → f0 boost + duration stretch + amplitude increase. Speaking rate (phonemes/sec, default ~12). Pause insertion at phrase boundaries
- `voice.rs` — VoiceProfile { base_f0, f0_range, formant_scale, breathiness, vibrato_rate, vibrato_depth, jitter, shimmer }. Presets: male (f0=120Hz, formant_scale=1.0), female (f0=220Hz, formant_scale=1.17), child (f0=300Hz, formant_scale=1.3). Vibrato via naad LFO modulating f0 (rate ~5Hz, depth ~±5%)
- `sequence.rs` — PhonemeSequence (ordered list of Phoneme + duration + prosody). Coarticulation: formant targets blend across phoneme boundaries (50ms transition windows). DiPhone { left, right, transition }. render_sequence(voice, phonemes, prosody) → Vec<f32>. Timing: each phoneme gets base duration modified by speaking rate and stress

**Key tests**: male /a/ F1 peak within 5% of 730Hz (spectral analysis of output), glottal pulse period at 120Hz = 8.33ms, vowel formant transitions smooth (no clicks at boundaries), female voice F1 values scale by ~1.17x, jitter/shimmer produce non-periodic but stable output, phoneme sequence roundtrip (known input → expected spectral shape)
**Consumers**: dhvani (text-to-speech pipeline, agent voice output, personality-shaped speech via bhava prosody parameters)

---

## 11. shravan (Sanskrit: श्रवण — hearing) — Audio Codecs

**Domain**: Audio format decoding and encoding — WAV, FLAC, Opus, Vorbis, MP3, AAC, ALAC, AIFF, PCM conversions

**Modules**:
- `error.rs` — ShravanError: UnsupportedFormat, InvalidHeader, DecodeError, EncodeError, IoError, EndOfStream. thiserror, #[non_exhaustive]
- `format.rs` — AudioFormat enum (Wav, Flac, Opus, Vorbis, Mp3, Aac, Alac, Aiff, RawPcm). #[non_exhaustive]. FormatInfo { format, sample_rate, channels, bit_depth, duration_secs, total_samples }. detect_format(header: &[u8]) -> Result<AudioFormat> — magic byte detection
- `pcm.rs` — PcmFormat enum (I16, I24, I32, F32, F64). Sample trait for conversion between formats. interleave/deinterleave. Bit depth conversion with dithering (TPDF). SampleBuffer<T> for typed audio buffers
- `wav.rs` — WavDecoder: parse RIFF/WAVE header, read PCM/IEEE float data chunks, support 8/16/24/32-bit int and 32/64-bit float. WavEncoder: write valid RIFF/WAVE with correct chunk sizes. Handles BWF (Broadcast Wave) extension chunks
- `flac.rs` — FlacDecoder: parse STREAMINFO metadata block, frame headers, subframe decoding (constant, verbatim, fixed, LPC). Residual coding (Rice/Rice2). FlacEncoder: LPC analysis, residual coding, frame assembly. Lossless verification via MD5
- `opus.rs` — OpusDecoder: parse Ogg container, decode SILK/CELT/Hybrid frames. OpusEncoder: CELT mode encoding for music, bitrate control. Uses MDCT (from hisab FFT). Handles sample rate 48kHz native, resampling for others
- `vorbis.rs` — VorbisDecoder: parse Ogg container, codebook decode, floor/residue decode, MDCT inverse. VorbisEncoder: psychoacoustic model (simplified), codebook generation, floor/residue encoding. Window functions (Vorbis window)
- `mp3.rs` — Mp3Decoder: parse MPEG-1/2 Layer III frames, Huffman decode, IMDCT, synthesis filterbank, joint stereo. Decode only — no encoder (patent-encumbered legacy). ID3v1/ID3v2 tag reading
- `aac.rs` — AacDecoder: parse ADTS frames, spectral decode, TNS, PNS, IMDCT, synthesis filterbank. LC profile minimum. AacEncoder: psychoacoustic model, quantization, Huffman coding. ADTS framing
- `alac.rs` — AlacDecoder: parse Apple Lossless frames, adaptive FIR prediction, entropy decoding. AlacEncoder: prediction, entropy coding. Lossless. Container-agnostic (works with MP4 or raw)
- `resample.rs` — Resampler for sample rate conversion. Windowed sinc interpolation (Lanczos kernel). quality_factor controls filter length. resample(input, from_rate, to_rate, quality) -> Vec<f32>
- `codec.rs` — Unified codec trait: `trait AudioDecoder { fn info(&self) -> FormatInfo; fn decode_frame(&mut self) -> Result<SampleBuffer<f32>>; }`. `trait AudioEncoder { fn encode_frame(&mut self, samples: &[f32]) -> Result<Vec<u8>>; fn finalize(&mut self) -> Result<Vec<u8>>; }`. open_decoder(data: &[u8]) -> Result<Box<dyn AudioDecoder>> auto-detects format
- `tag.rs` — AudioMetadata { title, artist, album, track, year, genre, comment, cover_art }. Read from ID3v2 (MP3), Vorbis comments (FLAC/Ogg), iTunes metadata (AAC/ALAC). Write support for Vorbis comments

**Key tests**: WAV roundtrip (encode → decode → bit-exact), FLAC lossless roundtrip (MD5 match), Opus encode/decode at 128kbps (PESQ > 4.0 or SNR > 30dB), MP3 decode of reference file matches known samples within tolerance, format detection from magic bytes (all formats), resample 44100→48000→44100 roundtrip within 0.1% error, PCM bit depth conversion I16→F32→I16 lossless
**Consumers**: dhvani (audio pipeline codec layer), nidhi (sample file loading — WAV, FLAC, SF2/SFZ decode), jalwa (media playback), tarang (audio track codec delegation), shruti (project file audio import/export)

---

## 12. tanmatra (Sanskrit: तन्मात्र — subtle element) — Atomic & Subatomic Physics

**Domain**: Nuclear structure, radioactive decay, particle physics (Standard Model), atomic structure (electron shells, spectral lines), nuclear reactions

**Modules**:
- `error.rs` — TanmatraError: InvalidElement, InvalidIsotope, InvalidParticle, DecayFailed, InvalidEnergy, ComputationError. thiserror, #[non_exhaustive]
- `particle.rs` — Standard Model particles. Quark enum (Up, Down, Charm, Strange, Top, Bottom) with charge (+2/3 or -1/3), mass_mev, color_charge. Lepton enum (Electron, Muon, Tau, ElectronNeutrino, MuonNeutrino, TauNeutrino) with charge, mass_mev. Boson enum (Photon, Gluon, WPlus, WMinus, Z, Higgs) with mass_mev, spin. FundamentalConstants: ELECTRON_MASS=0.511 MeV, PROTON_MASS=938.272 MeV, NEUTRON_MASS=939.565 MeV, ALPHA=1/137.036 (fine structure), HBAR=6.582e-16 eV·s. All values from CODATA 2022
- `nucleus.rs` — Nucleus { atomic_number: u16 (Z), mass_number: u16 (A), neutrons: u16 (N=A-Z) }. Binding energy via semi-empirical mass formula (Bethe-Weizsäcker): B = a_v*A - a_s*A^(2/3) - a_c*Z(Z-1)/A^(1/3) - a_a*(A-2Z)²/4A + δ(A,Z). Coefficients: a_v=15.67, a_s=17.23, a_c=0.714, a_a=93.15 MeV. mass_defect(Z, A) = Z*m_p + N*m_n - M (actual mass). binding_energy_per_nucleon(Z, A). is_stable(Z, A) -> bool (check against known stable nuclides). nuclear_radius(A) = r_0 * A^(1/3) where r_0=1.2 fm. Presets for common isotopes: H-1, He-4, C-12, Fe-56, U-235, U-238
- `decay.rs` — DecayMode enum (Alpha, BetaMinus, BetaPlus, Gamma, ElectronCapture, Fission, ProtonEmission, NeutronEmission). #[non_exhaustive]. RadioactiveIsotope { nucleus, half_life_seconds: f64, decay_modes: Vec<(DecayMode, f64)> (branching ratios sum to 1.0) }. decay_constant(half_life) = ln(2)/t_half. activity(N_0, lambda, t) = lambda * N_0 * e^(-lambda*t) in Becquerels. remaining_atoms(N_0, lambda, t) = N_0 * e^(-lambda*t). alpha_decay(Z, A) -> (Z-2, A-4) + He-4. beta_minus_decay(Z, A) -> (Z+1, A) + e- + antineutrino. decay_chain(isotope, time_steps) -> Vec<(Nucleus, f64)> — Bateman equations for sequential decay. Known isotopes: C-14 (t½=5730y), U-235 (t½=7.04e8y), U-238 (t½=4.47e9y), Ra-226 (t½=1600y), Co-60 (t½=5.27y), I-131 (t½=8.02d), Po-210 (t½=138d)
- `atomic.rs` — ElectronShell { n: u8, l: u8, ml: i8, ms: f32 }. Quantum numbers validation (n≥1, 0≤l<n, -l≤ml≤l, ms=±0.5). max_electrons_in_shell(n) = 2n². electron_configuration(Z) -> Vec<(u8, u8, u8)> (n, l, count) via Aufbau principle with Madelung rule exceptions (Cr, Cu, etc.). ionization_energy(Z) in eV for first 36 elements (real NIST data). ElectronOrbital enum (S, P, D, F). spectral_line(Z, n_upper, n_lower) -> f64 in nm — Rydberg formula: 1/λ = R_∞ * Z² * (1/n_lower² - 1/n_upper²) where R_∞=1.097e7 m⁻¹. Hydrogen Balmer series: H-alpha=656.3nm, H-beta=486.1nm, H-gamma=434.0nm
- `reaction.rs` — NuclearReaction { reactants: Vec<Nucleus>, products: Vec<Nucleus>, q_value_mev: f64 }. q_value(reactants, products) = (Σm_reactants - Σm_products) * c². is_exothermic(q) = q > 0. Fusion: deuterium_tritium() -> He-4 + n + 17.6 MeV. Fission: u235_fission() -> approximate products + ~200 MeV + 2.5n. cross_section basics: CrossSection { energy_mev: f64, barn: f64 } (1 barn = 1e-24 cm²)
- `interaction.rs` — Four fundamental forces as data: Strong { range_fm: 1.0, relative_strength: 1.0, mediator: Gluon }, Electromagnetic { range: infinite, relative_strength: 1/137, mediator: Photon }, Weak { range_fm: 0.001, relative_strength: 1e-6, mediator: WZ }, Gravity { range: infinite, relative_strength: 6e-39, mediator: Graviton(theoretical) }. coulomb_barrier(Z1, Z2, r) = k*Z1*Z2*e²/r

**Key tests**: Fe-56 has highest binding energy per nucleon (~8.8 MeV), H Balmer H-alpha = 656.3nm, C-14 half life = 5730 years, alpha decay of U-238 → Th-234 + He-4, electron configuration of Fe (Z=26) = [Ar]3d⁶4s², mass defect of He-4 ≈ 0.0304 amu, DT fusion Q-value ≈ 17.6 MeV, proton mass ≈ 938.272 MeV, fine structure constant ≈ 1/137
**Consumers**: kimiya (nuclear chemistry, radiochemistry), kana (particle state vectors), prakash (spectral line generation), kiran/joshua (nuclear simulation, radiation effects), bhava v3.0 (universal constants as consciousness substrate)

---

## 13. bodh (Sanskrit: बोध — awareness, understanding) — Psychology

**Domain**: Cognition, perception, learning, decision-making, psychometrics, psychophysics

**Modules**:
- `error.rs` — BodhError: InvalidParameter, ModelFailed, MeasurementError, ComputationError. thiserror, #[non_exhaustive]
- `psychometrics.rs` — BigFive measurement (not simulation — that's bhava). ItemResponse { score: f32, confidence: f32 }. cronbachs_alpha(items: &[Vec<f32>]) -> f64 — internal consistency reliability. factor_analysis basics. Likert scale utilities. test_reliability, split_half_reliability
- `cognition.rs` — WorkingMemory { phonological_loop_capacity: usize, visuospatial_capacity: usize, central_executive_load: f32 }. DualProcess { system1_speed_ms: f64, system2_speed_ms: f64 }. cognitive_load(tasks) -> f64. attention_bottleneck(stimuli, capacity) -> filtered stimuli
- `psychophysics.rs` — weber_fechner(stimulus_intensity: f64, reference: f64, k: f64) -> f64 — perceived difference. stevens_power_law(stimulus: f64, k: f64, exponent: f64) -> f64 — sensation magnitude ψ = k·S^n. fitts_law(distance: f64, width: f64) -> f64 — movement time. hicks_law(choices: usize, b: f64) -> f64 — decision time RT = a + b·log₂(n)
- `learning.rs` — ebbinghaus_forgetting(strength: f64, time: f64, stability: f64) -> f64 — R = e^(-t/S). spaced_repetition_interval(repetition: u32, ease: f64) -> f64. LearningCurve { trials: Vec<f64> }. classical_conditioning, operant_conditioning schedule types (fixed_ratio, variable_ratio, fixed_interval, variable_interval)
- `decision.rs` — prospect_theory_value(outcome: f64, reference: f64, alpha: f64, beta: f64, lambda: f64) -> f64 — Kahneman/Tversky value function. expected_utility(outcomes: &[(f64, f64)]) -> f64. anchoring_bias(anchor: f64, true_value: f64, adjustment_factor: f64) -> f64. bounded_rationality satisficing model
- `perception.rs` — SignalDetection { hit_rate: f64, false_alarm_rate: f64 }. d_prime(hits, false_alarms) -> f64 — sensitivity measure. gestalt_grouping principles as enum (Proximity, Similarity, Closure, Continuity, CommonFate). color_perception (links to prakash spectral)
- `development.rs` — PiagetStage enum (Sensorimotor, Preoperational, ConcreteOperational, FormalOperational). cognitive_development_model. erikson_stages (8 psychosocial stages)

**Key tests**: Weber-Fechner with k=1 and ΔI/I=0.1 gives correct JND, Fitts' Law with D=256 W=4 gives ~7 bits ID, Ebbinghaus curve at t=0 gives R=1.0, prospect theory is concave for gains and convex for losses, d' of 0 means chance performance, Hick's Law with 8 choices gives RT ≈ a+3b
**Consumers**: bhava (psychometric validation of personality measurements), kiran/joshua (NPC cognition, player modeling), agnosai (decision-making models for agents)
**Depends on**: hisab (math), pramana (statistics)

---

## 14. sangha (Sanskrit: सङ्घ — community, assembly) — Sociology

**Domain**: Social networks, game theory, group dynamics, population models, opinion dynamics, collective behavior

**Modules**:
- `error.rs` — SanghaError: InvalidNetwork, InvalidPopulation, SimulationFailed, ComputationError. thiserror, #[non_exhaustive]
- `network.rs` — SocialNetwork (adjacency list, weighted edges). watts_strogatz(n, k, beta) -> SocialNetwork — small-world model. barabasi_albert(n, m) -> SocialNetwork — scale-free model. erdos_renyi(n, p) -> SocialNetwork — random graph. clustering_coefficient, average_path_length, degree_distribution. dunbar_layers: [5, 15, 50, 150] (intimates → acquaintances). homophily_index(network, attribute) -> f64
- `game_theory.rs` — PayoffMatrix, Strategy, NashEquilibrium. prisoners_dilemma() -> PayoffMatrix. find_nash_equilibria(matrix) -> Vec<NashEquilibrium>. iterated_prisoners_dilemma(strategies, rounds) -> scores. evolutionary_stable_strategy(population, payoffs) -> Option<Strategy>. tit_for_tat, always_cooperate, always_defect, pavlov strategies
- `opinion.rs` — voter_model(network, opinions, steps) -> Vec<Opinion> — binary opinion dynamics. deffuant_model(agents, threshold, mu) -> convergence — bounded confidence. opinion_polarization detection. consensus_time estimation. echo_chamber_index(network, opinions) -> f64
- `group.rs` — Group { members: Vec<AgentId>, cohesion: f64 }. tuckman_stage enum (Forming, Storming, Norming, Performing, Adjourning). social_loafing(group_size: usize, individual_effort: f64) -> f64 — Ringelmann effect. groupthink_risk(cohesion, insulation, leader_bias) -> f64. collective_intelligence_factor(diversity, independence, decentralization) -> f64
- `population.rs` — logistic_growth(n: f64, r: f64, k: f64) -> f64 — dN/dt = rN(1-N/K). sir_model(s, i, r, beta, gamma, dt) -> (S, I, R) — epidemiological. r_naught(beta, gamma) -> f64 — basic reproduction number. herd_immunity_threshold(r0) -> f64 — 1 - 1/R₀. demographic_transition stages
- `influence.rs` — conformity_threshold(individual_conviction: f64, group_pressure: f64, group_size: usize) -> bool — Asch-inspired. milgram_obedience model. social_proof_weight(adopters: usize, population: usize) -> f64. innovation_diffusion(adopters, population, p, q) -> f64 — Bass diffusion model
- `inequality.rs` — gini_coefficient(incomes: &[f64]) -> f64. lorenz_curve(incomes: &[f64]) -> Vec<(f64, f64)>. pareto_distribution(x_min, alpha) -> samples. mobility_index

**Key tests**: Watts-Strogatz with β=0 gives regular lattice (clustering~0.5), β=1 gives random (short paths), Gini of equal distribution = 0, herd immunity for R₀=3 is 0.667, prisoner's dilemma has (Defect,Defect) as Nash equilibrium, logistic growth at K/2 gives maximum growth rate, SIR with R₀<1 gives declining epidemic
**Consumers**: kiran/joshua (NPC social behavior, faction dynamics), agnosai (multi-agent coordination), bhava (social context for emotion), bodh (group decision-making)
**Depends on**: hisab (graph types, math), pramana (statistics, distributions)

---

## 15. jivanu (Hindi: जीवाणु — microbe, bacterium) — Microbiology

**Domain**: Microbial growth, metabolism, genetics, epidemiology, biofilm, antibiotic resistance

**Modules**:
- `error.rs` — JivanuError: InvalidConcentration, InvalidRate, SimulationFailed, ComputationError. thiserror, #[non_exhaustive]
- `growth.rs` — exponential_growth(n0: f64, rate: f64, time: f64) -> f64 — N = N₀·e^(rt). logistic_growth(n0, rate, capacity, time) -> f64. doubling_time(rate) -> f64 — t_d = ln(2)/r. monod_kinetics(s: f64, mu_max: f64, k_s: f64) -> f64 — μ = μ_max·S/(K_s+S). GrowthPhase enum (Lag, Exponential, Stationary, Death). growth_curve(params) -> Vec<(f64, f64)>. batch_culture, chemostat_steady_state(dilution_rate, substrate_feed)
- `metabolism.rs` — michaelis_menten(substrate: f64, v_max: f64, k_m: f64) -> f64 — v = V_max·[S]/(K_m+[S]). lineweaver_burk(v, s) -> (slope, intercept) — double reciprocal. MetabolicPathway { reactions: Vec<Reaction>, atp_yield: f64 }. glycolysis_atp() -> 2, oxidative_phosphorylation_atp() -> ~34. fermentation types (alcoholic, lactic). enzyme_inhibition (competitive, uncompetitive, noncompetitive) with Ki
- `genetics.rs` — mutation_rate(mutations: u64, bases: u64, generations: u64) -> f64. horizontal_gene_transfer { conjugation, transduction, transformation }. selection_coefficient(fitness_mutant: f64, fitness_wildtype: f64) -> f64. hardy_weinberg(p: f64) -> (f64, f64, f64) — (p², 2pq, q²). GeneticCode — codon table, translate(rna: &str) -> protein. gc_content(dna: &str) -> f64
- `epidemiology.rs` — sir_step(s, i, r, beta, gamma, dt) -> (S, I, R). seir_step with exposed compartment. r_naught(beta, gamma) -> f64. herd_immunity_threshold(r0) -> f64. epidemic_peak(r0, s0) -> f64. basic_sir_trajectory(params, duration) -> Vec<(f64, f64, f64)>. case_fatality_rate, attack_rate
- `biofilm.rs` — BiofilmStage enum (Attachment, Microcolony, Maturation, Dispersal). attachment_rate(surface_energy: f64, flow_rate: f64) -> f64. quorum_sensing(signal_concentration: f64, threshold: f64) -> bool. diffusion_through_matrix(nutrient: f64, thickness: f64, diffusivity: f64) -> f64 — Fick's law application. biofilm_growth_model
- `resistance.rs` — mic(antibiotic: &str, organism: &str) -> Option<f64> — minimum inhibitory concentration lookup. kill_curve(concentration: f64, mic: f64, time: f64) -> f64 — survival fraction. resistance_transfer_rate(donor_freq: f64, contact_rate: f64, transfer_efficiency: f64) -> f64. AntibioticClass enum (BetaLactam, Aminoglycoside, Fluoroquinolone, Macrolide, Tetracycline, Glycopeptide)
- `taxonomy.rs` — Domain enum (Bacteria, Archaea, Eukarya). GramStain enum (Positive, Negative). CellShape enum (Coccus, Bacillus, Spirillum, Vibrio, Spirochete). OxygenRequirement enum (Obligate Aerobe, Obligate Anaerobe, Facultative, Microaerophilic). classify basic morphological and metabolic properties

**Key tests**: Monod with S>>K_s gives μ≈μ_max, doubling time at μ=0.693/hr is 1 hour, Michaelis-Menten at [S]=K_m gives v=V_max/2, glycolysis yields 2 ATP, Hardy-Weinberg p=0.6 gives genotype frequencies (0.36, 0.48, 0.16), R₀=2.5 gives herd immunity at 0.6, GC content of "ATGC" is 0.5, exponential growth N₀=100 at t=1 with r=ln(2) gives N=200
**Consumers**: sangha (epidemiological models feed social dynamics), kimiya (biochemistry overlap), kiran/joshua (ecosystem simulation, disease mechanics), medical/health applications
**Depends on**: hisab (math, ODE solvers), pramana (statistics), kimiya (chemical reactions, enzyme kinetics)

---

## GPU Foundation: mabda (Arabic: مبدأ — origin, principle)

**Not a science crate** — mabda is the shared GPU foundation that science crates use for compute acceleration. Extracted from soorat's lower layers to eliminate wgpu version sprawl across the ecosystem.

**Modules**:
- `context.rs` — GpuContext: instance, adapter, device, queue lifecycle. Headless (compute) or surface-compatible (rendering) init paths
- `buffer.rs` — create_storage_buffer, create_uniform_buffer, create_staging_buffer, read_buffer, read_buffer_typed. Typed GPU readback via bytemuck
- `compute.rs` — ComputePipeline: WGSL shader + bind group layout + dispatch. with_layout() for custom bindings. workgroups_1d/2d helpers
- `texture.rs` — Texture (GPU texture + view + sampler), TextureCache (keyed cache with bind groups). from_rgba, from_bytes, from_color
- `render_target.rs` — RenderTarget: offscreen framebuffer with read_pixels readback
- `profiler.rs` — FrameProfiler (EMA CPU timing), GpuTimestamps (wgpu timestamp queries for per-pass GPU timing)
- `capabilities.rs` — GpuCapabilities: adapter info, limits, feature detection. WebGPU compatibility constants
- `color.rs` — Color: RGBA f32, conversions (u8, hex, array, wgpu), lerp, luminance
- `error.rs` — GpuError: AdapterNotFound, DeviceRequest, Shader, Pipeline, Buffer, Readback, Texture

**Features**: `graphics` (textures, render targets), `compute` (pipelines, buffers), `image` (PNG/JPEG loading), `full`
**Status**: Scaffolded (0.1.0). 43 tests, 5 benchmarks, all clean. wgpu 29, MSRV 1.89
**Consumers**: soorat (rendering), rasa (image compute), ranga (GPU pixel ops), bijli (FDTD compute), aethersafta (compositing via soorat), kiran (via soorat)
**Replaces**: per-project wgpu device init, buffer management, and compute dispatch (soorat gpu.rs, rasa-gpu GpuDevice, bijli WgpuBackend init)

---

## Research Applications

The science crate stack enables computational physics research beyond AGNOS application development. These are future exploration areas that become feasible once the individual crates are mature and cross-crate data flow works without direct dependency pinning.

### Lightning Energy Capture Simulation

**Problem**: Lightning delivers ~1-5 GJ in ~30μs (terawatts instantaneous power). No existing materials can absorb that power density. Staged absorption designs (plasma channel → magnetic field compression → sacrificial supercapacitor banks) need multi-physics simulation to explore.

**Science crates involved**:
- **bijli** (EM) — FDTD simulation of the plasma channel, EM field propagation, current waveform through capture apparatus
- **hisab** (math) — numerical PDE solvers for heat equation, parametric sweep infrastructure
- **mabda** (GPU) — compute acceleration for FDTD and thermal sweeps. Bijli's ComputeBackend trait + mabda's GpuContext
- **impetus** (physics) — mechanical stress modeling on capture hardware under thermal shock
- **dravya** (materials) — material property tables: thermal conductivity, breakdown voltage, phase transitions under extreme conditions
- **prakash** (optics) — spectral characterization of plasma channel thermal radiation

**Missing capability**: Magnetohydrodynamics (MHD) — coupled conductive fluid + EM field simulation. Would require a new module in bijli or a dedicated crate. Plasma at ~30,000K behaves as conductive fluid governed by both Navier-Stokes and Maxwell's equations simultaneously.

**Architecture**: Cross-crate data flow via shared grid/field types (hisab vectors, field arrays). No direct dependencies between physics domains. Each crate reads/writes common formats. An orchestration layer handles the simulation pipeline:

```
bijli (EM field)  ──→  shared grid types  ←── thermal solver (heat equation)
                            ↑
                    impetus (mechanical stress)
                            ↑
                    dravya (material properties)
```

**Prerequisites**: Optional dependency decoupling complete, shared field/grid types in agnostik or hisab, GPU compute via mabda stable, MHD module exists.

## 16. hisab-mimamsa (Sanskrit: मीमांसा — critical inquiry) — Theoretical Physics

**Domain**: General relativity, quantum field theory, cosmology, unified field models

**Modules**:
- `relativity/lorentz.rs` — Special relativity: Lorentz factor, four-vectors, boosts, time dilation, length contraction, velocity addition, relativistic Doppler, kinetic/rest energy, momentum
- `relativity/metric.rs` — Spacetime metrics: Schwarzschild radius, gravitational time dilation, redshift, ISCO, photon sphere, orbital velocity. Metric types: Minkowski, Schwarzschild, Kerr, FLRW, Reissner-Nordström
- `relativity/geodesic.rs` — Geodesics: effective potential, light deflection (Eddington), Shapiro delay, geodesic classification
- `relativity/black_hole.rs` — Black hole thermodynamics: Hawking temperature (T=ℏc³/8πGMk_B), Bekenstein-Hawking entropy (S=k_B·A/4l_P²), evaporation time, surface gravity
- `relativity/lensing.rs` — Gravitational lensing: Einstein ring radius, point-lens magnification, critical surface density
- `cosmology/friedmann.rs` — Friedmann equations: H(z), critical density, deceleration parameter, age of universe. Planck 2018 ΛCDM parameters (H₀=67.4, Ω_m=0.315, Ω_Λ=0.685)
- `cosmology/expansion.rs` — Cosmic expansion: comoving/luminosity/angular diameter distances, lookback time, Hubble distance, scale factor, CMB temperature T(z)=T₀(1+z)
- `quantum_field/` — QFT: propagators, vacuum energy, running coupling constants (planned v0.2.0)
- `unified/` — GR+QFT bridge: holographic principle, fixed point convergence, scale invariance (planned v0.3.0)

**Key tests**: electron rest energy ≈ 0.511 MeV, Sun r_s ≈ 2953 m, solar light deflection ≈ 1.75 arcsec, age of universe ≈ 13.8 Gyr, CMB T₀ = 2.7255 K, Hawking T inversely proportional to mass, Lorentz boost preserves interval
**Consumers**: bhava v2-v3 (Scale 3-7 bridges), tara (stellar physics), falak (orbital), kana (quantum), kiran/joshua (cosmological simulation), the paper
**Core dep**: hisab (math foundation — linear algebra, calculus, ODE solvers)

---

### Other Potential Research Domains

- **Fusion reactor design** — bijli EM confinement + thermal + plasma stability (tokamak/stellarator geometry via hisab spatial types)
- **Atmospheric modeling** — pavan aerodynamics + badal weather + falak orbital mechanics for satellite observation planning
- **Seismic simulation** — wave propagation (bijli-style FDTD adapted for elastic waves) through geological material models (dravya)
- **Acoustic room design** — goonj room simulation + impetus structural vibration + dravya material absorption properties
