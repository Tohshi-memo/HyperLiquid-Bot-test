# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T13:22:35.378137+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.25` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0477` n `13`; crypto_alt avg `0.2165` n `240`; crypto_major avg `0.2778` n `8`; equity avg `0.1729` n `206`; fx avg `0.028` n `6`; index avg `0.0101` n `27`; metal avg `-0.03` n `21`; unknown avg `1.1795` n `1378`
- 1h: commodity avg `-0.0704` n `13`; crypto_alt avg `0.3263` n `240`; crypto_major avg `0.6543` n `8`; equity avg `0.3176` n `206`; fx avg `0.0244` n `6`; index avg `0.0324` n `27`; metal avg `-0.037` n `21`; unknown avg `1.5676` n `1348`
- 4h: commodity avg `-0.042` n `13`; crypto_alt avg `0.6918` n `240`; crypto_major avg `0.6449` n `8`; equity avg `0.2162` n `206`; fx avg `0.022` n `6`; index avg `0.0089` n `27`; metal avg `-0.106` n `21`; unknown avg `279.4476` n `1270`
- 24h: commodity avg `-0.3987` n `13`; crypto_alt avg `-3.239` n `240`; crypto_major avg `-2.3714` n `8`; equity avg `-2.0855` n `206`; fx avg `0.1097` n `6`; index avg `-0.1404` n `27`; metal avg `-0.4826` n `21`; unknown avg `354.955` n `997`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
