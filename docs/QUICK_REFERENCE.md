# SEPAS v2.0 Quick Reference

## 19 Bijective Glyphs
- `◎` (`@`) Sep · `↗` (`~+>`) Sway+ · `↘` (`~->`) Sway- · `≡` (`===`) Identity Pact
- `⇄` (`<=>`) Bidirectional Pact · `⫶` (`|||`) Pass · `⊘` (`!!`) Wall · `✦` (`**`) Stasis
- `◉` (`(?)`) Observe · `⟳` (`<~>`) Feedback · `⬡` (`<<>>`) Envelope · `◫` (`##`) Field
- `∿` (`~~`) Rhythm · `⤺` (`<<~`) Echo · `±` (`+/-`) Uncertainty · `⇌` (`<>`) Bridge
- `◇` (`*?*`) Spectrum · `⇢` (`-->`) Pulse-Step · `≋` (`~~=`) Assimilation

## Essential Commands
```sh
./bin/sepas check realm.sepas
./bin/sepas settle realm.sepas --receipt out.json
./bin/sepas verify-receipt out.json
./bin/sepas explore examples/atlas/09_spectrum_sweep.sepas
./bin/sepas sensitivity examples/01_lunar_greenhouse.sepas
./bin/sepasc realm.sepas -o realm.sepc --disasm
./bin/sepas-vm realm.sepc --probes
./bin/sepas-debug realm.sepas           # Raw source mode
./bin/sepas-debug realm.sepc            # Compiled seal mode
./bin/sepas-debug --diff old.sepc new.sepc
./bin/sepas-gui --self-test
```
