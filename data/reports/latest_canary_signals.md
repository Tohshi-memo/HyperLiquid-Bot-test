# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T10:52:45.626053+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `-0.164` n `240`; crypto_major avg `-0.0032` n `8`; equity avg `0.0085` n `170`; fx avg `0.0` n `6`; index avg `0.0004` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.7921` n `1286`
- 1h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.3592` n `240`; crypto_major avg `-0.0932` n `8`; equity avg `0.0013` n `170`; fx avg `0.0043` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0068` n `21`; unknown avg `6.035` n `1244`
- 4h: commodity avg `0.0046` n `13`; crypto_alt avg `0.114` n `240`; crypto_major avg `0.1302` n `8`; equity avg `-0.0659` n `170`; fx avg `-0.019` n `6`; index avg `0.0048` n `27`; metal avg `0.0056` n `21`; unknown avg `6.2264` n `1164`
- 24h: commodity avg `0.1279` n `13`; crypto_alt avg `4.1079` n `240`; crypto_major avg `5.7601` n `8`; equity avg `3.1466` n `170`; fx avg `-0.1137` n `6`; index avg `0.2269` n `27`; metal avg `0.2756` n `21`; unknown avg `8.0702` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
