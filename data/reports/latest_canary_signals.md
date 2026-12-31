# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T17:37:37.237030+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.108` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.9103` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7749` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.07` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.7652` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0689` n `13`; crypto_alt avg `-0.2418` n `240`; crypto_major avg `-0.0407` n `8`; equity avg `-0.1846` n `212`; fx avg `-0.0167` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0429` n `21`; unknown avg `-0.4176` n `1502`
- 1h: commodity avg `0.0264` n `13`; crypto_alt avg `-0.2207` n `240`; crypto_major avg `0.0077` n `8`; equity avg `-0.2756` n `212`; fx avg `-0.0089` n `6`; index avg `-0.0566` n `27`; metal avg `-0.0666` n `21`; unknown avg `7.2357` n `1480`
- 4h: commodity avg `0.1948` n `13`; crypto_alt avg `-3.0358` n `240`; crypto_major avg `-2.9132` n `8`; equity avg `-1.148` n `212`; fx avg `-0.0398` n `6`; index avg `-0.1383` n `27`; metal avg `-0.0029` n `21`; unknown avg `11.442` n `1460`
- 24h: commodity avg `1.0245` n `13`; crypto_alt avg `-0.7132` n `240`; crypto_major avg `0.8674` n `8`; equity avg `-1.7318` n `212`; fx avg `-0.1428` n `6`; index avg `-0.2208` n `27`; metal avg `1.3561` n `21`; unknown avg `1.5931` n `1077`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1347`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
