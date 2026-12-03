# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T08:22:30.953120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `3.8267` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.8176` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-3.7871` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `-3.7735` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0422` n `13`; crypto_alt avg `-0.0235` n `240`; crypto_major avg `-0.018` n `8`; equity avg `-0.015` n `168`; fx avg `0.0047` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0998` n `21`; unknown avg `0.4131` n `1227`
- 1h: commodity avg `-0.0491` n `13`; crypto_alt avg `0.3105` n `240`; crypto_major avg `0.3815` n `8`; equity avg `0.2853` n `168`; fx avg `-0.0099` n `6`; index avg `0.0198` n `27`; metal avg `-0.0751` n `21`; unknown avg `0.0538` n `1207`
- 4h: commodity avg `-0.1198` n `13`; crypto_alt avg `-3.1563` n `240`; crypto_major avg `-3.8933` n `8`; equity avg `-0.1062` n `168`; fx avg `0.0525` n `6`; index avg `-0.0666` n `27`; metal avg `-0.0757` n `21`; unknown avg `-0.2057` n `1167`
- 24h: commodity avg `-0.3919` n `13`; crypto_alt avg `-3.6196` n `240`; crypto_major avg `-5.9147` n `8`; equity avg `2.6204` n `168`; fx avg `-0.1962` n `6`; index avg `0.1838` n `27`; metal avg `0.8146` n `21`; unknown avg `286.2604` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0453`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0452`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0449`, n `668`, weak_sample_signal
