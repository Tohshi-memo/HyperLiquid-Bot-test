# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T23:52:32.545327+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.6009` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0496` n `13`; crypto_alt avg `0.4758` n `240`; crypto_major avg `0.3042` n `8`; equity avg `-0.0471` n `206`; fx avg `0.0021` n `6`; index avg `-0.0155` n `27`; metal avg `0.0111` n `21`; unknown avg `0.8917` n `1371`
- 1h: commodity avg `-0.3458` n `13`; crypto_alt avg `-0.2649` n `240`; crypto_major avg `-0.3207` n `8`; equity avg `-0.3455` n `206`; fx avg `-0.019` n `6`; index avg `-0.0814` n `27`; metal avg `-0.1486` n `21`; unknown avg `3.2056` n `1347`
- 4h: commodity avg `-0.3862` n `13`; crypto_alt avg `-1.695` n `240`; crypto_major avg `-1.6582` n `8`; equity avg `-0.3355` n `206`; fx avg `-0.0088` n `6`; index avg `-0.0573` n `27`; metal avg `-0.2708` n `21`; unknown avg `11.3364` n `1205`
- 24h: commodity avg `-0.4058` n `13`; crypto_alt avg `-1.2844` n `240`; crypto_major avg `-0.5254` n `8`; equity avg `-0.1018` n `206`; fx avg `-0.0412` n `6`; index avg `-0.0304` n `27`; metal avg `-0.0838` n `21`; unknown avg `172.7584` n `1003`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
