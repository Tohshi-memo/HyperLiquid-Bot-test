# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T16:07:28.173937+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2555` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.1845` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1698` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0224` n `13`; crypto_alt avg `-0.0975` n `240`; crypto_major avg `-0.3363` n `8`; equity avg `-0.2574` n `169`; fx avg `-0.0` n `6`; index avg `-0.0349` n `27`; metal avg `0.0181` n `21`; unknown avg `0.2581` n `1242`
- 1h: commodity avg `-0.119` n `13`; crypto_alt avg `-0.2683` n `240`; crypto_major avg `-0.6732` n `8`; equity avg `-0.5827` n `169`; fx avg `0.0422` n `6`; index avg `-0.0725` n `27`; metal avg `-0.1238` n `21`; unknown avg `0.4218` n `1242`
- 4h: commodity avg `-0.055` n `13`; crypto_alt avg `-1.2253` n `240`; crypto_major avg `-2.3105` n `8`; equity avg `-1.6907` n `169`; fx avg `0.0651` n `6`; index avg `-0.1407` n `27`; metal avg `-0.126` n `21`; unknown avg `4.0674` n `1250`
- 24h: commodity avg `-0.3561` n `13`; crypto_alt avg `0.2564` n `240`; crypto_major avg `-2.7824` n `8`; equity avg `3.323` n `169`; fx avg `0.1358` n `6`; index avg `0.0458` n `27`; metal avg `-0.0836` n `21`; unknown avg `10.5319` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
