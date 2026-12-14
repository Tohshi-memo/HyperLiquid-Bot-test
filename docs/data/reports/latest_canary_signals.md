# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T09:22:35.792025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0426` n `13`; crypto_alt avg `-0.0415` n `240`; crypto_major avg `0.0423` n `8`; equity avg `0.2208` n `169`; fx avg `0.0117` n `6`; index avg `0.021` n `27`; metal avg `0.033` n `21`; unknown avg `0.1106` n `1277`
- 1h: commodity avg `-0.0455` n `13`; crypto_alt avg `-0.2915` n `240`; crypto_major avg `-0.4797` n `8`; equity avg `-0.0359` n `169`; fx avg `0.0411` n `6`; index avg `-0.0135` n `27`; metal avg `0.0224` n `21`; unknown avg `181.0874` n `1105`
- 4h: commodity avg `-0.0818` n `13`; crypto_alt avg `-0.6425` n `240`; crypto_major avg `-0.5004` n `8`; equity avg `0.4126` n `169`; fx avg `0.0418` n `6`; index avg `0.0172` n `27`; metal avg `-0.2498` n `21`; unknown avg `191.2165` n `1045`
- 24h: commodity avg `0.18` n `13`; crypto_alt avg `-0.6837` n `240`; crypto_major avg `-1.3517` n `8`; equity avg `-0.7171` n `169`; fx avg `0.0089` n `6`; index avg `-0.0473` n `27`; metal avg `-0.5351` n `21`; unknown avg `0.0487` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1652`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1009`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
