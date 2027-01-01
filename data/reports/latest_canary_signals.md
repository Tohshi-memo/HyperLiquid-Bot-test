# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T21:07:33.732408+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2122` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.5953` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5583` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1734` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0177` n `13`; crypto_alt avg `-0.6366` n `240`; crypto_major avg `-0.7608` n `8`; equity avg `-0.1124` n `212`; fx avg `0.0029` n `6`; index avg `-0.0145` n `27`; metal avg `-0.0268` n `21`; unknown avg `5.3431` n `1285`
- 1h: commodity avg `0.3022` n `13`; crypto_alt avg `-1.0343` n `240`; crypto_major avg `-1.202` n `8`; equity avg `-0.1536` n `212`; fx avg `-0.0005` n `6`; index avg `-0.0286` n `27`; metal avg `-0.0418` n `21`; unknown avg `6.17` n `1285`
- 4h: commodity avg `0.5904` n `13`; crypto_alt avg `-1.6128` n `240`; crypto_major avg `-1.6218` n `8`; equity avg `-0.2022` n `212`; fx avg `0.0016` n `6`; index avg `-0.0265` n `27`; metal avg `-0.0635` n `21`; unknown avg `5.4044` n `1213`
- 24h: commodity avg `0.47` n `13`; crypto_alt avg `0.9603` n `240`; crypto_major avg `-0.0649` n `8`; equity avg `-0.1179` n `212`; fx avg `0.0458` n `6`; index avg `-0.0224` n `27`; metal avg `-0.0623` n `21`; unknown avg `1.3334` n `1062`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1399`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
