# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T21:22:41.095620+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1878` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.0469` n `240`; crypto_major avg `-0.1106` n `8`; equity avg `-0.0238` n `206`; fx avg `-0.0095` n `6`; index avg `0.0001` n `27`; metal avg `-0.0148` n `21`; unknown avg `-0.1489` n `1496`
- 1h: commodity avg `0.0081` n `13`; crypto_alt avg `0.0761` n `240`; crypto_major avg `0.0123` n `8`; equity avg `-0.0293` n `206`; fx avg `-0.009` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.5661` n `1308`
- 4h: commodity avg `-0.203` n `13`; crypto_alt avg `-0.8629` n `240`; crypto_major avg `-1.2293` n `8`; equity avg `-0.6253` n `206`; fx avg `-0.0297` n `6`; index avg `-0.0415` n `27`; metal avg `-0.1833` n `21`; unknown avg `0.6142` n `1194`
- 24h: commodity avg `-0.3335` n `13`; crypto_alt avg `0.2271` n `240`; crypto_major avg `-1.9249` n `8`; equity avg `-1.1374` n `206`; fx avg `-0.2124` n `6`; index avg `-0.1088` n `27`; metal avg `-0.2791` n `21`; unknown avg `0.6744` n `1128`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
