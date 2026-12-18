# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T16:07:43.749531+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0244` n `13`; crypto_alt avg `0.2416` n `240`; crypto_major avg `0.2046` n `8`; equity avg `0.059` n `170`; fx avg `-0.0194` n `6`; index avg `0.0208` n `27`; metal avg `0.0082` n `21`; unknown avg `0.0292` n `1249`
- 1h: commodity avg `0.026` n `13`; crypto_alt avg `0.4615` n `240`; crypto_major avg `0.7436` n `8`; equity avg `0.7699` n `170`; fx avg `-0.0261` n `6`; index avg `0.1294` n `27`; metal avg `0.0457` n `21`; unknown avg `29.476` n `1249`
- 4h: commodity avg `0.2918` n `13`; crypto_alt avg `0.9091` n `240`; crypto_major avg `1.3946` n `8`; equity avg `1.0833` n `170`; fx avg `-0.1156` n `6`; index avg `0.1136` n `27`; metal avg `-0.0043` n `21`; unknown avg `29.2375` n `1247`
- 24h: commodity avg `0.216` n `13`; crypto_alt avg `0.4225` n `240`; crypto_major avg `-0.4782` n `8`; equity avg `0.8249` n `170`; fx avg `-0.0281` n `6`; index avg `0.1519` n `27`; metal avg `-0.2592` n `21`; unknown avg `280.0034` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
