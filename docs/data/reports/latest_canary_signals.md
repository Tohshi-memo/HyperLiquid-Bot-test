# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T07:52:27.630485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.5099` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.027` n `13`; crypto_alt avg `-0.2624` n `240`; crypto_major avg `-0.2135` n `8`; equity avg `-0.0496` n `169`; fx avg `-0.0117` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.4603` n `1271`
- 1h: commodity avg `0.0411` n `13`; crypto_alt avg `-0.118` n `240`; crypto_major avg `-0.0176` n `8`; equity avg `-0.0181` n `169`; fx avg `-0.0135` n `6`; index avg `0.0009` n `27`; metal avg `-0.034` n `21`; unknown avg `2.5276` n `1255`
- 4h: commodity avg `0.0322` n `13`; crypto_alt avg `0.8952` n `240`; crypto_major avg `1.4578` n `8`; equity avg `0.0864` n `169`; fx avg `-0.0387` n `6`; index avg `-0.006` n `27`; metal avg `-0.0521` n `21`; unknown avg `19.3878` n `1224`
- 24h: commodity avg `-0.5965` n `13`; crypto_alt avg `-9.9464` n `240`; crypto_major avg `-9.9569` n `8`; equity avg `-0.6182` n `169`; fx avg `-0.0093` n `6`; index avg `-0.0696` n `27`; metal avg `1.2107` n `21`; unknown avg `1.3831` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0847`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
