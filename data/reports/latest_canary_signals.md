# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T13:22:33.827928+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.0352` n `240`; crypto_major avg `-0.0093` n `8`; equity avg `-0.0019` n `206`; fx avg `0.0` n `6`; index avg `-0.0` n `27`; metal avg `0.0008` n `21`; unknown avg `0.1141` n `1371`
- 1h: commodity avg `0.0032` n `13`; crypto_alt avg `0.085` n `240`; crypto_major avg `0.1234` n `8`; equity avg `0.0191` n `206`; fx avg `-0.0012` n `6`; index avg `-0.0023` n `27`; metal avg `0.0005` n `21`; unknown avg `-0.3519` n `1347`
- 4h: commodity avg `0.01` n `13`; crypto_alt avg `-0.2156` n `240`; crypto_major avg `-0.1693` n `8`; equity avg `0.0602` n `206`; fx avg `0.0106` n `6`; index avg `0.0094` n `27`; metal avg `0.0115` n `21`; unknown avg `1.5058` n `1329`
- 24h: commodity avg `-0.0498` n `13`; crypto_alt avg `0.0139` n `240`; crypto_major avg `0.1031` n `8`; equity avg `0.453` n `203`; fx avg `0.0005` n `6`; index avg `0.0068` n `27`; metal avg `0.0454` n `21`; unknown avg `153.3078` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
