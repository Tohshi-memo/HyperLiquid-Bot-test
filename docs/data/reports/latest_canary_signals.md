# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T22:07:34.403812+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.57` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.7541` n `13`; crypto_alt avg `0.1119` n `240`; crypto_major avg `0.1494` n `8`; equity avg `-0.0254` n `206`; fx avg `-0.0085` n `6`; index avg `-0.0034` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.5376` n `1350`
- 1h: commodity avg `0.6948` n `13`; crypto_alt avg `0.0532` n `240`; crypto_major avg `-0.0219` n `8`; equity avg `-0.0404` n `206`; fx avg `0.0048` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0149` n `21`; unknown avg `0.4865` n `1336`
- 4h: commodity avg `0.7087` n `13`; crypto_alt avg `0.369` n `240`; crypto_major avg `0.2794` n `8`; equity avg `0.7327` n `206`; fx avg `0.0216` n `6`; index avg `0.0671` n `27`; metal avg `0.0846` n `21`; unknown avg `1.6138` n `1176`
- 24h: commodity avg `-0.0974` n `13`; crypto_alt avg `-2.7871` n `240`; crypto_major avg `-2.3186` n `8`; equity avg `-1.0529` n `206`; fx avg `0.08` n `6`; index avg `-0.0594` n `27`; metal avg `-0.4418` n `21`; unknown avg `11.5074` n `931`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
