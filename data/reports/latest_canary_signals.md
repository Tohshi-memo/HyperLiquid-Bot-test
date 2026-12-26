# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T05:52:32.976694+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.631` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6155` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0017` n `13`; crypto_alt avg `0.0541` n `240`; crypto_major avg `0.0484` n `8`; equity avg `0.0089` n `198`; fx avg `-0.0095` n `6`; index avg `0.0067` n `27`; metal avg `-0.0001` n `21`; unknown avg `-0.3347` n `1374`
- 1h: commodity avg `0.017` n `13`; crypto_alt avg `0.1735` n `240`; crypto_major avg `0.2082` n `8`; equity avg `0.0457` n `198`; fx avg `-0.0093` n `6`; index avg `0.0051` n `27`; metal avg `0.0035` n `21`; unknown avg `65.6792` n `1354`
- 4h: commodity avg `-0.0127` n `13`; crypto_alt avg `-0.7517` n `240`; crypto_major avg `-1.6379` n `8`; equity avg `-0.1641` n `198`; fx avg `0.002` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0224` n `21`; unknown avg `5.9579` n `1336`
- 24h: commodity avg `0.1082` n `13`; crypto_alt avg `-0.6042` n `240`; crypto_major avg `-1.6126` n `8`; equity avg `-0.2898` n `198`; fx avg `0.004` n `6`; index avg `-0.0333` n `27`; metal avg `0.033` n `21`; unknown avg `294.2005` n `1068`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
