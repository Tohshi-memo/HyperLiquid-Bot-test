# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T10:52:26.849516+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_index_leads_crypto: score `1.1081` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `0.0276` n `240`; crypto_major avg `-0.1357` n `8`; equity avg `-0.0366` n `169`; fx avg `-0.0059` n `6`; index avg `-0.0074` n `27`; metal avg `0.0007` n `21`; unknown avg `0.0067` n `1278`
- 1h: commodity avg `0.0006` n `13`; crypto_alt avg `-0.2266` n `240`; crypto_major avg `-0.7745` n `8`; equity avg `-0.2345` n `169`; fx avg `-0.0071` n `6`; index avg `-0.0247` n `27`; metal avg `-0.0089` n `21`; unknown avg `1.1953` n `1264`
- 4h: commodity avg `-0.0157` n `13`; crypto_alt avg `-0.751` n `240`; crypto_major avg `-1.1314` n `8`; equity avg `-0.2755` n `169`; fx avg `-0.0104` n `6`; index avg `-0.0233` n `27`; metal avg `-0.0026` n `21`; unknown avg `1.5243` n `1228`
- 24h: commodity avg `0.0801` n `13`; crypto_alt avg `0.5873` n `240`; crypto_major avg `0.2367` n `8`; equity avg `0.3162` n `169`; fx avg `0.0081` n `6`; index avg `0.0201` n `27`; metal avg `0.0418` n `21`; unknown avg `113.1659` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
