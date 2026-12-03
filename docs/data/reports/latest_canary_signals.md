# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T09:22:25.330843+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.9917` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.9153` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.8718` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.3971` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0114` n `13`; crypto_alt avg `-0.2742` n `240`; crypto_major avg `-0.4028` n `8`; equity avg `-0.055` n `168`; fx avg `0.0038` n `6`; index avg `-0.0101` n `27`; metal avg `0.0234` n `21`; unknown avg `0.9611` n `1263`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `-0.4265` n `240`; crypto_major avg `-0.8743` n `8`; equity avg `-0.5832` n `168`; fx avg `-0.0255` n `6`; index avg `-0.0678` n `27`; metal avg `-0.0654` n `21`; unknown avg `165.6866` n `1251`
- 4h: commodity avg `-0.0772` n `13`; crypto_alt avg `-2.2126` n `240`; crypto_major avg `-2.9925` n `8`; equity avg `-0.5954` n `168`; fx avg `0.0044` n `6`; index avg `-0.1207` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.5129` n `1175`
- 24h: commodity avg `-0.3335` n `13`; crypto_alt avg `-3.7764` n `240`; crypto_major avg `-6.2651` n `8`; equity avg `2.0216` n `168`; fx avg `-0.2679` n `6`; index avg `0.1208` n `27`; metal avg `0.6959` n `21`; unknown avg `285.4034` n `967`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0471`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0461`, n `668`, weak_sample_signal
