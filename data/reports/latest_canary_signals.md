# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T18:07:24.514381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7508` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.7352` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.5271` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.5128` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.46` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.9934` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `1.7246` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `-0.0562` n `240`; crypto_major avg `-0.0044` n `8`; equity avg `0.0951` n `169`; fx avg `-0.0008` n `6`; index avg `0.0126` n `27`; metal avg `-0.009` n `21`; unknown avg `0.3209` n `1227`
- 1h: commodity avg `0.0272` n `13`; crypto_alt avg `1.708` n `240`; crypto_major avg `2.54` n `8`; equity avg `0.8154` n `169`; fx avg `-0.0007` n `6`; index avg `0.0795` n `27`; metal avg `0.0129` n `21`; unknown avg `4.1862` n `1199`
- 4h: commodity avg `0.0555` n `13`; crypto_alt avg `2.8731` n `240`; crypto_major avg `2.7907` n `8`; equity avg `0.7973` n `169`; fx avg `0.0285` n `6`; index avg `0.0663` n `27`; metal avg `0.0399` n `21`; unknown avg `28.6126` n `1183`
- 24h: commodity avg `-0.094` n `13`; crypto_alt avg `-8.4709` n `240`; crypto_major avg `-8.8353` n `8`; equity avg `-0.8376` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0468` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.6455` n `1021`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
