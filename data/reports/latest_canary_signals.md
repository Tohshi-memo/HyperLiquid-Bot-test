# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T17:22:34.549920+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.0504` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.9745` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `3.6268` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `3.6244` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `2.8671` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `2.801` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.29` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `1.2149` n `240`; crypto_major avg `1.4744` n `8`; equity avg `0.3622` n `169`; fx avg `0.0` n `6`; index avg `0.0438` n `27`; metal avg `0.0157` n `21`; unknown avg `14.6378` n `1269`
- 1h: commodity avg `0.0274` n `13`; crypto_alt avg `3.8546` n `240`; crypto_major avg `3.6518` n `8`; equity avg `0.7847` n `169`; fx avg `-0.0033` n `6`; index avg `0.0887` n `27`; metal avg `0.025` n `21`; unknown avg `20.8111` n `1249`
- 4h: commodity avg `0.0123` n `13`; crypto_alt avg `4.2093` n `240`; crypto_major avg `4.0627` n `8`; equity avg `1.2617` n `169`; fx avg `0.0255` n `6`; index avg `0.1332` n `27`; metal avg `0.0882` n `21`; unknown avg `10.7047` n `1227`
- 24h: commodity avg `-0.1321` n `13`; crypto_alt avg `-9.6547` n `240`; crypto_major avg `-10.7218` n `8`; equity avg `-1.9516` n `169`; fx avg `-0.0217` n `6`; index avg `-0.1695` n `27`; metal avg `-0.0862` n `21`; unknown avg `192.6153` n `1061`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
