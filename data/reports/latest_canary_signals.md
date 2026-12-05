# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T07:37:29.880590+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.06` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.6495` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5506` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `-0.053` n `240`; crypto_major avg `-0.2366` n `8`; equity avg `0.007` n `169`; fx avg `0.0004` n `6`; index avg `0.0049` n `27`; metal avg `-0.0099` n `21`; unknown avg `2.4343` n `1271`
- 1h: commodity avg `0.0321` n `13`; crypto_alt avg `0.4222` n `240`; crypto_major avg `0.624` n `8`; equity avg `0.118` n `169`; fx avg `-0.0008` n `6`; index avg `0.0095` n `27`; metal avg `-0.0106` n `21`; unknown avg `2.2237` n `1257`
- 4h: commodity avg `0.0154` n `13`; crypto_alt avg `1.0351` n `240`; crypto_major avg `1.5986` n `8`; equity avg `0.048` n `169`; fx avg `-0.0265` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0509` n `21`; unknown avg `19.7002` n `1220`
- 24h: commodity avg `-0.6454` n `13`; crypto_alt avg `-10.2258` n `240`; crypto_major avg `-10.379` n `8`; equity avg `-0.7115` n `169`; fx avg `-0.0009` n `6`; index avg `-0.0815` n `27`; metal avg `1.166` n `21`; unknown avg `-0.674` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
