# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T23:22:31.877653+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.8884` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6654` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.6475` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1684` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0466` n `13`; crypto_alt avg `-0.3482` n `240`; crypto_major avg `-0.5443` n `8`; equity avg `-0.1153` n `206`; fx avg `-0.0119` n `6`; index avg `-0.017` n `27`; metal avg `-0.0559` n `21`; unknown avg `0.6767` n `1373`
- 1h: commodity avg `-0.3391` n `13`; crypto_alt avg `-1.0568` n `240`; crypto_major avg `-1.2254` n `8`; equity avg `-0.3096` n `206`; fx avg `-0.0144` n `6`; index avg `-0.057` n `27`; metal avg `-0.1067` n `21`; unknown avg `1.3725` n `1333`
- 4h: commodity avg `-0.3678` n `13`; crypto_alt avg `-1.8093` n `240`; crypto_major avg `-1.9124` n `8`; equity avg `-0.2649` n `206`; fx avg `-0.0079` n `6`; index avg `-0.024` n `27`; metal avg `-0.247` n `21`; unknown avg `4.5379` n `1193`
- 24h: commodity avg `-0.4177` n `13`; crypto_alt avg `-1.4244` n `240`; crypto_major avg `-0.7516` n `8`; equity avg `-0.0374` n `206`; fx avg `-0.0335` n `6`; index avg `-0.0045` n `27`; metal avg `-0.0268` n `21`; unknown avg `172.6915` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
