# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T00:22:35.474271+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.1991` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.9676` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.66` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `2.1168` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.374` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0106` n `13`; crypto_alt avg `-0.3011` n `240`; crypto_major avg `-0.4119` n `8`; equity avg `-0.1867` n `188`; fx avg `0.0032` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0314` n `21`; unknown avg `0.9023` n `1368`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `-0.9562` n `240`; crypto_major avg `-1.3034` n `8`; equity avg `-0.1137` n `188`; fx avg `0.0088` n `6`; index avg `0.0706` n `27`; metal avg `-0.0175` n `21`; unknown avg `0.4955` n `1338`
- 4h: commodity avg `-0.069` n `13`; crypto_alt avg `2.3325` n `240`; crypto_major avg `3.1301` n `8`; equity avg `1.0133` n `188`; fx avg `0.0051` n `6`; index avg `0.1354` n `27`; metal avg `0.1625` n `21`; unknown avg `9.4509` n `1186`
- 24h: commodity avg `0.623` n `13`; crypto_alt avg `2.3451` n `240`; crypto_major avg `3.7954` n `8`; equity avg `-1.841` n `188`; fx avg `0.0592` n `6`; index avg `-0.087` n `27`; metal avg `-0.1944` n `21`; unknown avg `5.1622` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1332`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
