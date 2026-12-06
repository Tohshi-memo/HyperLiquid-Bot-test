# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T13:37:27.196084+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.1762` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1292` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.7004` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3729` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `-0.5946` n `240`; crypto_major avg `-1.0864` n `8`; equity avg `-0.1083` n `169`; fx avg `-0.0008` n `6`; index avg `0.0014` n `27`; metal avg `-0.0118` n `21`; unknown avg `18.8863` n `1271`
- 1h: commodity avg `0.0635` n `13`; crypto_alt avg `-0.6283` n `240`; crypto_major avg `-1.3571` n `8`; equity avg `-0.164` n `169`; fx avg `0.012` n `6`; index avg `0.0158` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.0716` n `1259`
- 4h: commodity avg `0.0668` n `13`; crypto_alt avg `2.0433` n `240`; crypto_major avg `2.196` n `8`; equity avg `0.4956` n `169`; fx avg `-0.0154` n `6`; index avg `0.0795` n `27`; metal avg `0.0198` n `21`; unknown avg `262.6713` n `1185`
- 24h: commodity avg `0.1735` n `13`; crypto_alt avg `7.853` n `240`; crypto_major avg `8.7024` n `8`; equity avg `1.7237` n `169`; fx avg `0.0706` n `6`; index avg `0.0753` n `27`; metal avg `0.1318` n `21`; unknown avg `71.2204` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
