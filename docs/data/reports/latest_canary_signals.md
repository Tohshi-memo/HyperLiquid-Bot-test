# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T12:37:32.486136+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.37` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.059` n `13`; crypto_alt avg `0.2033` n `240`; crypto_major avg `0.27` n `8`; equity avg `0.002` n `206`; fx avg `0.0017` n `6`; index avg `0.004` n `27`; metal avg `-0.0203` n `21`; unknown avg `0.5141` n `1374`
- 1h: commodity avg `-0.1348` n `13`; crypto_alt avg `0.0801` n `240`; crypto_major avg `-0.0247` n `8`; equity avg `-0.3533` n `206`; fx avg `0.0041` n `6`; index avg `-0.0163` n `27`; metal avg `-0.0539` n `21`; unknown avg `-0.0584` n `1334`
- 4h: commodity avg `0.0813` n `13`; crypto_alt avg `0.5462` n `240`; crypto_major avg `0.4023` n `8`; equity avg `-0.1439` n `206`; fx avg `-0.0014` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0534` n `21`; unknown avg `318.3955` n `1270`
- 24h: commodity avg `-0.3982` n `13`; crypto_alt avg `-3.3292` n `240`; crypto_major avg `-2.6662` n `8`; equity avg `-2.3863` n `206`; fx avg `0.0862` n `6`; index avg `-0.1703` n `27`; metal avg `-0.4632` n `21`; unknown avg `405.7876` n `997`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
