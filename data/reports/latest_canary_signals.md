# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T07:37:44.285862+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.1028` n `240`; crypto_major avg `0.0342` n `8`; equity avg `0.0084` n `170`; fx avg `0.0102` n `6`; index avg `-0.0004` n `27`; metal avg `0.0561` n `21`; unknown avg `7.7254` n `1289`
- 1h: commodity avg `-0.1014` n `13`; crypto_alt avg `-0.3355` n `240`; crypto_major avg `-0.112` n `8`; equity avg `0.0898` n `170`; fx avg `-0.005` n `6`; index avg `0.0032` n `27`; metal avg `0.0043` n `21`; unknown avg `8.5098` n `1257`
- 4h: commodity avg `-0.1932` n `13`; crypto_alt avg `-0.1665` n `240`; crypto_major avg `0.4733` n `8`; equity avg `0.5697` n `170`; fx avg `-0.0496` n `6`; index avg `0.0524` n `27`; metal avg `0.0152` n `21`; unknown avg `4.7391` n `1229`
- 24h: commodity avg `-0.1311` n `13`; crypto_alt avg `-2.1599` n `240`; crypto_major avg `-0.7499` n `8`; equity avg `1.1053` n `170`; fx avg `-0.1197` n `6`; index avg `0.0891` n `27`; metal avg `0.0855` n `21`; unknown avg `1.1495` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
