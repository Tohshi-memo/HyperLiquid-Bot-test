# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T07:07:30.746209+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `-0.2046` n `240`; crypto_major avg `-0.4315` n `8`; equity avg `-0.1` n `169`; fx avg `-0.0042` n `6`; index avg `-0.0135` n `27`; metal avg `0.0262` n `21`; unknown avg `0.2572` n `1264`
- 1h: commodity avg `0.0628` n `13`; crypto_alt avg `-0.5419` n `240`; crypto_major avg `-0.9903` n `8`; equity avg `-0.1875` n `169`; fx avg `0.0046` n `6`; index avg `-0.0185` n `27`; metal avg `0.0347` n `21`; unknown avg `0.8315` n `1256`
- 4h: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.8543` n `240`; crypto_major avg `-0.9146` n `8`; equity avg `0.5391` n `169`; fx avg `-0.0297` n `6`; index avg `-0.0386` n `27`; metal avg `-0.0669` n `21`; unknown avg `0.8183` n `1222`
- 24h: commodity avg `-0.1031` n `13`; crypto_alt avg `1.3502` n `240`; crypto_major avg `0.9555` n `8`; equity avg `0.2485` n `169`; fx avg `0.1356` n `6`; index avg `-0.1188` n `27`; metal avg `-0.1568` n `21`; unknown avg `45.1198` n `1118`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1621`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1532`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
