# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T23:07:27.616576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.3427` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.271` n `13`; crypto_alt avg `-0.0649` n `240`; crypto_major avg `-0.0764` n `8`; equity avg `-0.1384` n `206`; fx avg `-0.0089` n `6`; index avg `-0.0371` n `27`; metal avg `-0.0295` n `21`; unknown avg `0.649` n `1347`
- 1h: commodity avg `-0.2878` n `13`; crypto_alt avg `-0.806` n `240`; crypto_major avg `-0.7104` n `8`; equity avg `-0.1624` n `206`; fx avg `0.0053` n `6`; index avg `-0.0375` n `27`; metal avg `-0.0486` n `21`; unknown avg `0.9622` n `1319`
- 4h: commodity avg `-0.3331` n `13`; crypto_alt avg `-1.4485` n `240`; crypto_major avg `-1.3448` n `8`; equity avg `-0.1012` n `206`; fx avg `0.0032` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0857` n `21`; unknown avg `3.9334` n `1195`
- 24h: commodity avg `-0.373` n `13`; crypto_alt avg `-1.0152` n `240`; crypto_major avg `-0.2429` n `8`; equity avg `0.0863` n `206`; fx avg `-0.0217` n `6`; index avg `0.0116` n `27`; metal avg `0.0308` n `21`; unknown avg `172.4657` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
