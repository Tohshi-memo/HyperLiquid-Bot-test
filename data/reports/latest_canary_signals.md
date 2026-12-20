# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T04:07:27.889555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `0.0036` n `240`; crypto_major avg `0.045` n `8`; equity avg `-0.0049` n `170`; fx avg `-0.0065` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0031` n `21`; unknown avg `0.0803` n `1260`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `0.3435` n `240`; crypto_major avg `0.1449` n `8`; equity avg `-0.0584` n `170`; fx avg `-0.0199` n `6`; index avg `-0.0047` n `27`; metal avg `-0.0023` n `21`; unknown avg `0.303` n `1258`
- 4h: commodity avg `-0.0167` n `13`; crypto_alt avg `-0.734` n `240`; crypto_major avg `-0.9432` n `8`; equity avg `-0.2812` n `170`; fx avg `-0.021` n `6`; index avg `-0.0294` n `27`; metal avg `-0.0386` n `21`; unknown avg `5.1875` n `1246`
- 24h: commodity avg `-0.004` n `13`; crypto_alt avg `-0.3118` n `240`; crypto_major avg `-0.5859` n `8`; equity avg `-0.3497` n `170`; fx avg `-0.0215` n `6`; index avg `-0.0301` n `27`; metal avg `-0.0535` n `21`; unknown avg `8.2073` n `928`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
