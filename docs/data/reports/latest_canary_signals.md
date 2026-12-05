# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T14:22:34.286568+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_commodity_crypto_divergence: score `3.4593` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `3.3857` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.5333` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.49` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.4814` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.4688` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.3232` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `2.2932` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0284` n `13`; crypto_alt avg `1.1872` n `240`; crypto_major avg `1.1265` n `8`; equity avg `0.2446` n `169`; fx avg `-0.0008` n `6`; index avg `0.008` n `27`; metal avg `0.022` n `21`; unknown avg `2.1672` n `1267`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `2.9782` n `240`; crypto_major avg `3.4532` n `8`; equity avg `1.16` n `169`; fx avg `-0.0046` n `6`; index avg `0.1104` n `27`; metal avg `0.0675` n `21`; unknown avg `2.9987` n `1257`
- 4h: commodity avg `-0.0609` n `13`; crypto_alt avg `-1.8783` n `240`; crypto_major avg `-2.5297` n `8`; equity avg `-0.2065` n `169`; fx avg `-0.0145` n `6`; index avg `0.0036` n `27`; metal avg `-0.0483` n `21`; unknown avg `178.483` n `1207`
- 24h: commodity avg `-0.1673` n `13`; crypto_alt avg `-12.4012` n `240`; crypto_major avg `-12.9875` n `8`; equity avg `-1.8329` n `169`; fx avg `-0.018` n `6`; index avg `-0.1708` n `27`; metal avg `0.3321` n `21`; unknown avg `187.3937` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
