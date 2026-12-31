# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T18:07:43.368134+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.1641` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.8136` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7349` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.627` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0674` n `13`; crypto_alt avg `0.2566` n `240`; crypto_major avg `0.2015` n `8`; equity avg `0.0965` n `212`; fx avg `0.0022` n `6`; index avg `0.0234` n `27`; metal avg `0.0423` n `21`; unknown avg `0.5351` n `1476`
- 1h: commodity avg `-0.0336` n `13`; crypto_alt avg `0.3306` n `240`; crypto_major avg `0.2377` n `8`; equity avg `-0.2595` n `212`; fx avg `-0.0056` n `6`; index avg `-0.0376` n `27`; metal avg `-0.0388` n `21`; unknown avg `2.685` n `1478`
- 4h: commodity avg `0.2742` n `13`; crypto_alt avg `-2.7167` n `240`; crypto_major avg `-2.8899` n `8`; equity avg `-1.2629` n `212`; fx avg `-0.0528` n `6`; index avg `-0.155` n `27`; metal avg `-0.0763` n `21`; unknown avg `11.9379` n `1460`
- 24h: commodity avg `0.9029` n `13`; crypto_alt avg `0.0141` n `240`; crypto_major avg `1.5308` n `8`; equity avg `-1.4855` n `212`; fx avg `-0.1466` n `6`; index avg `-0.1807` n `27`; metal avg `1.4407` n `21`; unknown avg `1.6534` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
