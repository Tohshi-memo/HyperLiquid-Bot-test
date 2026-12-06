# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T02:37:27.412392+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5882` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5818` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0039` n `13`; crypto_alt avg `0.1425` n `240`; crypto_major avg `0.449` n `8`; equity avg `0.1374` n `169`; fx avg `0.0013` n `6`; index avg `0.0053` n `27`; metal avg `-0.0035` n `21`; unknown avg `7.9494` n `1263`
- 1h: commodity avg `0.0191` n `13`; crypto_alt avg `-0.238` n `240`; crypto_major avg `0.6301` n `8`; equity avg `-0.1652` n `169`; fx avg `0.0155` n `6`; index avg `-0.0007` n `27`; metal avg `-0.004` n `21`; unknown avg `19.0688` n `1253`
- 4h: commodity avg `0.0336` n `13`; crypto_alt avg `0.4248` n `240`; crypto_major avg `1.5632` n `8`; equity avg `-0.0186` n `169`; fx avg `0.0045` n `6`; index avg `-0.0948` n `27`; metal avg `-0.025` n `21`; unknown avg `0.1129` n `1221`
- 24h: commodity avg `0.0988` n `13`; crypto_alt avg `2.4662` n `240`; crypto_major avg `1.8266` n `8`; equity avg `0.3491` n `169`; fx avg `0.0269` n `6`; index avg `-0.0656` n `27`; metal avg `-0.0724` n `21`; unknown avg `273.9352` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
