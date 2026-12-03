# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T06:52:35.253349+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.6318` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-3.3478` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.2876` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.2296` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.5996` n `240`; crypto_major avg `-0.7446` n `8`; equity avg `-0.0561` n `168`; fx avg `0.006` n `6`; index avg `0.0076` n `27`; metal avg `0.099` n `21`; unknown avg `0.2578` n `1267`
- 1h: commodity avg `0.0966` n `13`; crypto_alt avg `-0.265` n `240`; crypto_major avg `-0.2853` n `8`; equity avg `0.3808` n `168`; fx avg `0.0412` n `6`; index avg `0.0171` n `27`; metal avg `0.2566` n `21`; unknown avg `0.3356` n `1225`
- 4h: commodity avg `-0.0254` n `13`; crypto_alt avg `-2.5612` n `240`; crypto_major avg `-3.255` n `8`; equity avg `0.3768` n `168`; fx avg `0.0346` n `6`; index avg `0.0326` n `27`; metal avg `0.0928` n `21`; unknown avg `-0.387` n `1201`
- 24h: commodity avg `-0.2182` n `13`; crypto_alt avg `-2.5578` n `240`; crypto_major avg `-4.713` n `8`; equity avg `2.7775` n `168`; fx avg `-0.1612` n `6`; index avg `0.2416` n `27`; metal avg `1.0959` n `21`; unknown avg `229.1927` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0481`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0459`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0437`, n `668`, weak_sample_signal
