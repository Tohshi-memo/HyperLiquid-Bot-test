# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T09:07:35.955778+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.5543` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.5109` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `3.5057` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.9533` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0008` n `13`; crypto_alt avg `-0.513` n `240`; crypto_major avg `-0.5243` n `8`; equity avg `-0.1627` n `168`; fx avg `-0.0057` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0207` n `21`; unknown avg `321.261` n `1247`
- 1h: commodity avg `-0.053` n `13`; crypto_alt avg `-0.1752` n `240`; crypto_major avg `-0.4912` n `8`; equity avg `-0.5434` n `168`; fx avg `-0.0245` n `6`; index avg `-0.062` n `27`; metal avg `-0.1881` n `21`; unknown avg `499.502` n `1213`
- 4h: commodity avg `-0.1092` n `13`; crypto_alt avg `-2.8437` n `240`; crypto_major avg `-3.6201` n `8`; equity avg `-0.6668` n `168`; fx avg `0.0064` n `6`; index avg `-0.1144` n `27`; metal avg `-0.0658` n `21`; unknown avg `0.7675` n `1167`
- 24h: commodity avg `-0.2773` n `13`; crypto_alt avg `-3.5516` n `240`; crypto_major avg `-5.893` n `8`; equity avg `2.2233` n `168`; fx avg `-0.2614` n `6`; index avg `0.1371` n `27`; metal avg `0.6849` n `21`; unknown avg `285.55` n `967`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0465`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0459`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0456`, n `668`, weak_sample_signal
