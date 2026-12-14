# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T06:37:53.198596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0182` n `13`; crypto_alt avg `-0.0695` n `240`; crypto_major avg `-0.1343` n `8`; equity avg `0.0519` n `169`; fx avg `0.0158` n `6`; index avg `0.0063` n `27`; metal avg `-0.001` n `21`; unknown avg `-0.1252` n `1275`
- 1h: commodity avg `0.0768` n `13`; crypto_alt avg `0.2689` n `240`; crypto_major avg `0.537` n `8`; equity avg `0.364` n `169`; fx avg `-0.0048` n `6`; index avg `0.0148` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.2627` n `1219`
- 4h: commodity avg `0.1396` n `13`; crypto_alt avg `-0.0257` n `240`; crypto_major avg `-0.2693` n `8`; equity avg `-0.4352` n `169`; fx avg `0.0356` n `6`; index avg `-0.0554` n `27`; metal avg `-0.1845` n `21`; unknown avg `-0.032` n `1203`
- 24h: commodity avg `0.3` n `13`; crypto_alt avg `-0.4023` n `240`; crypto_major avg `-0.8981` n `8`; equity avg `-0.9275` n `169`; fx avg `-0.0217` n `6`; index avg `-0.0577` n `27`; metal avg `-0.3343` n `21`; unknown avg `837.5375` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
