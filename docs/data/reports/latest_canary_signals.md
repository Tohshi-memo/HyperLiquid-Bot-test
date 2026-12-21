# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T12:37:32.574333+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1059` n `13`; crypto_alt avg `0.0945` n `240`; crypto_major avg `-0.0509` n `8`; equity avg `-0.0603` n `186`; fx avg `0.0056` n `6`; index avg `-0.009` n `27`; metal avg `-0.0343` n `21`; unknown avg `-0.2607` n `1291`
- 1h: commodity avg `-0.1943` n `13`; crypto_alt avg `0.0874` n `240`; crypto_major avg `-0.0965` n `8`; equity avg `-0.4769` n `186`; fx avg `0.0142` n `6`; index avg `-0.0301` n `27`; metal avg `-0.0664` n `21`; unknown avg `0.2541` n `1263`
- 4h: commodity avg `0.0235` n `13`; crypto_alt avg `-0.8236` n `240`; crypto_major avg `-0.6686` n `8`; equity avg `-0.6026` n `186`; fx avg `0.0698` n `6`; index avg `0.0059` n `27`; metal avg `0.002` n `21`; unknown avg `-0.2017` n `1211`
- 24h: commodity avg `-0.15` n `13`; crypto_alt avg `-2.6919` n `240`; crypto_major avg `-2.6978` n `8`; equity avg `0.5773` n `186`; fx avg `-0.0914` n `6`; index avg `0.096` n `27`; metal avg `-0.0891` n `21`; unknown avg `0.4099` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
