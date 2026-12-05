# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T00:52:23.486923+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-7.2333` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-7.1958` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `7.1169` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.6913` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.3387` n `240`; crypto_major avg `-0.1898` n `8`; equity avg `-0.038` n `169`; fx avg `-0.0044` n `6`; index avg `0.0011` n `27`; metal avg `0.0162` n `21`; unknown avg `18.561` n `1270`
- 1h: commodity avg `-0.0358` n `13`; crypto_alt avg `-0.4547` n `240`; crypto_major avg `-0.8107` n `8`; equity avg `-0.1495` n `169`; fx avg `0.0165` n `6`; index avg `-0.0267` n `27`; metal avg `0.0652` n `21`; unknown avg `-0.556` n `1242`
- 4h: commodity avg `-0.1217` n `13`; crypto_alt avg `-8.9779` n `240`; crypto_major avg `-7.3175` n `8`; equity avg `-1.6262` n `169`; fx avg `-0.0217` n `6`; index avg `-0.2006` n `27`; metal avg `-0.0842` n `21`; unknown avg `0.8797` n `1140`
- 24h: commodity avg `-0.9031` n `13`; crypto_alt avg `-13.4168` n `240`; crypto_major avg `-13.4631` n `8`; equity avg `-5.878` n `169`; fx avg `0.0571` n `6`; index avg `-0.7002` n `27`; metal avg `0.1443` n `21`; unknown avg `9.6417` n `1009`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
