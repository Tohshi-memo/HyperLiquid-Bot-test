# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T07:37:27.185735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0248` n `13`; crypto_alt avg `-0.1569` n `240`; crypto_major avg `-0.1861` n `8`; equity avg `-0.0763` n `169`; fx avg `-0.0032` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0053` n `21`; unknown avg `0.453` n `1277`
- 1h: commodity avg `0.0186` n `13`; crypto_alt avg `-0.1679` n `240`; crypto_major avg `0.0056` n `8`; equity avg `-0.0403` n `169`; fx avg `-0.0054` n `6`; index avg `0.0058` n `27`; metal avg `-0.0102` n `21`; unknown avg `0.1046` n `1257`
- 4h: commodity avg `-0.0636` n `13`; crypto_alt avg `-0.4279` n `240`; crypto_major avg `0.3001` n `8`; equity avg `-0.0157` n `169`; fx avg `-0.0059` n `6`; index avg `0.0006` n `27`; metal avg `-0.0013` n `21`; unknown avg `-0.0769` n `1215`
- 24h: commodity avg `-0.8665` n `13`; crypto_alt avg `1.044` n `240`; crypto_major avg `1.2979` n `8`; equity avg `2.0787` n `169`; fx avg `-0.0826` n `6`; index avg `0.3158` n `27`; metal avg `0.4045` n `21`; unknown avg `7.5048` n `1032`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
