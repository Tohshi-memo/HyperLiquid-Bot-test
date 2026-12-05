# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T14:07:39.886833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `3.7152` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.6558` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.6291` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-3.1994` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `2.7245` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.6508` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.55` - Polymarket crypto volume is unusually high.
- 1h_crypto_equity_divergence: score `1.9972` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0277` n `13`; crypto_alt avg `0.2982` n `240`; crypto_major avg `1.1454` n `8`; equity avg `0.3466` n `169`; fx avg `-0.0028` n `6`; index avg `0.0419` n `27`; metal avg `0.0245` n `21`; unknown avg `11.3466` n `1251`
- 1h: commodity avg `-0.0383` n `13`; crypto_alt avg `2.0914` n `240`; crypto_major avg `2.6862` n `8`; equity avg `0.689` n `169`; fx avg `-0.0007` n `6`; index avg `0.0882` n `27`; metal avg `0.0354` n `21`; unknown avg `2.0625` n `1253`
- 4h: commodity avg `-0.0915` n `13`; crypto_alt avg `-3.2632` n `240`; crypto_major avg `-3.7206` n `8`; equity avg `-0.5212` n `169`; fx avg `-0.013` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0648` n `21`; unknown avg `178.6688` n `1203`
- 24h: commodity avg `-0.1973` n `13`; crypto_alt avg `-13.4876` n `240`; crypto_major avg `-13.9783` n `8`; equity avg `-2.4294` n `169`; fx avg `-0.015` n `6`; index avg `-0.2121` n `27`; metal avg `0.2367` n `21`; unknown avg `188.5192` n `1067`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
