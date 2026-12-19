# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T21:37:29.188222+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `0.0463` n `240`; crypto_major avg `0.0118` n `8`; equity avg `-0.0313` n `170`; fx avg `0.0004` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0012` n `21`; unknown avg `1.1829` n `1286`
- 1h: commodity avg `0.0105` n `13`; crypto_alt avg `0.4921` n `240`; crypto_major avg `0.3737` n `8`; equity avg `0.0424` n `170`; fx avg `0.0072` n `6`; index avg `0.0037` n `27`; metal avg `0.0045` n `21`; unknown avg `1.9251` n `1146`
- 4h: commodity avg `0.025` n `13`; crypto_alt avg `0.5951` n `240`; crypto_major avg `1.1129` n `8`; equity avg `0.1097` n `170`; fx avg `0.007` n `6`; index avg `0.0181` n `27`; metal avg `0.0145` n `21`; unknown avg `7.1852` n `1094`
- 24h: commodity avg `-0.1028` n `13`; crypto_alt avg `2.0609` n `240`; crypto_major avg `3.0749` n `8`; equity avg `0.4455` n `170`; fx avg `0.0632` n `6`; index avg `0.0187` n `27`; metal avg `0.0361` n `21`; unknown avg `27.0594` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
