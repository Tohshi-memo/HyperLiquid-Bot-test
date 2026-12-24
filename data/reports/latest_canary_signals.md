# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T19:07:28.771918+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.795` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7051` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1546` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0126` n `13`; crypto_alt avg `-0.1407` n `240`; crypto_major avg `-0.0757` n `8`; equity avg `-0.0168` n `198`; fx avg `0.0059` n `6`; index avg `-0.0006` n `27`; metal avg `0.0053` n `21`; unknown avg `0.4847` n `1350`
- 1h: commodity avg `0.028` n `13`; crypto_alt avg `-0.9221` n `240`; crypto_major avg `-1.1699` n `8`; equity avg `-0.1734` n `198`; fx avg `-0.0027` n `6`; index avg `-0.0153` n `27`; metal avg `0.0347` n `21`; unknown avg `0.8608` n `1348`
- 4h: commodity avg `-0.0645` n `13`; crypto_alt avg `-1.3249` n `240`; crypto_major avg `-1.8651` n `8`; equity avg `-0.5943` n `198`; fx avg `-0.0179` n `6`; index avg `-0.0701` n `27`; metal avg `-0.16` n `21`; unknown avg `2.1357` n `1336`
- 24h: commodity avg `-0.3983` n `13`; crypto_alt avg `1.3059` n `240`; crypto_major avg `1.2243` n `8`; equity avg `0.8934` n `197`; fx avg `0.0769` n `6`; index avg `0.0423` n `27`; metal avg `0.4066` n `21`; unknown avg `24.063` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
