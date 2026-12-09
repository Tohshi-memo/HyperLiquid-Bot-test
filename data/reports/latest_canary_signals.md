# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T10:52:36.587270+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.34` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.5127` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0658` n `13`; crypto_alt avg `-0.0216` n `240`; crypto_major avg `-0.0779` n `8`; equity avg `0.1582` n `169`; fx avg `0.0067` n `6`; index avg `0.0205` n `27`; metal avg `0.045` n `21`; unknown avg `0.5499` n `1274`
- 1h: commodity avg `-0.0158` n `13`; crypto_alt avg `0.2827` n `240`; crypto_major avg `0.7014` n `8`; equity avg `0.2171` n `169`; fx avg `0.0161` n `6`; index avg `0.0104` n `27`; metal avg `0.0178` n `21`; unknown avg `22.716` n `1258`
- 4h: commodity avg `-0.1617` n `13`; crypto_alt avg `0.5895` n `240`; crypto_major avg `1.6882` n `8`; equity avg `0.2691` n `169`; fx avg `0.0697` n `6`; index avg `0.0288` n `27`; metal avg `0.1755` n `21`; unknown avg `112.9999` n `1152`
- 24h: commodity avg `-0.4728` n `13`; crypto_alt avg `-1.5937` n `240`; crypto_major avg `0.9506` n `8`; equity avg `-1.5713` n `169`; fx avg `0.133` n `6`; index avg `-0.0923` n `27`; metal avg `-0.0274` n `21`; unknown avg `0.8654` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
