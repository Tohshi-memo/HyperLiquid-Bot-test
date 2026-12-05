# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T00:07:32.397831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-6.9392` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `6.8563` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-6.8498` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-5.503` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `3.1546` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `3.1503` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `3.002` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0059` n `13`; crypto_alt avg `-0.3737` n `240`; crypto_major avg `-0.7115` n `8`; equity avg `-0.0915` n `169`; fx avg `0.0032` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0046` n `21`; unknown avg `-0.4246` n `1238`
- 1h: commodity avg `0.0183` n `13`; crypto_alt avg `2.3564` n `240`; crypto_major avg `3.1686` n `8`; equity avg `0.1666` n `169`; fx avg `-0.0211` n `6`; index avg `0.0051` n `27`; metal avg `0.014` n `21`; unknown avg `2.8815` n `1240`
- 4h: commodity avg `-0.0673` n `13`; crypto_alt avg `-8.5909` n `240`; crypto_major avg `-7.0065` n `8`; equity avg `-1.5035` n `169`; fx avg `-0.0442` n `6`; index avg `-0.1502` n `27`; metal avg `-0.1567` n `21`; unknown avg `0.4449` n `1139`
- 24h: commodity avg `-0.8805` n `13`; crypto_alt avg `-13.4332` n `240`; crypto_major avg `-12.8876` n `8`; equity avg `-5.3454` n `169`; fx avg `0.0012` n `6`; index avg `-0.6042` n `27`; metal avg `0.1506` n `21`; unknown avg `9.9305` n `1003`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
