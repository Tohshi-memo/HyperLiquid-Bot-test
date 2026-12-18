# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T08:31:01.183469+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0129` n `13`; crypto_alt avg `-0.2953` n `240`; crypto_major avg `-0.0872` n `8`; equity avg `-0.0039` n `170`; fx avg `0.0183` n `6`; index avg `0.0035` n `27`; metal avg `-0.0062` n `21`; unknown avg `0.0849` n `1279`
- 1h: commodity avg `-0.0936` n `13`; crypto_alt avg `-0.1176` n `240`; crypto_major avg `-0.1806` n `8`; equity avg `0.4211` n `170`; fx avg `0.0348` n `6`; index avg `0.0344` n `27`; metal avg `0.0262` n `21`; unknown avg `-0.0574` n `1185`
- 4h: commodity avg `-0.1669` n `13`; crypto_alt avg `-0.2437` n `240`; crypto_major avg `-0.0073` n `8`; equity avg `0.2543` n `170`; fx avg `0.0275` n `6`; index avg `0.0258` n `27`; metal avg `0.0011` n `21`; unknown avg `0.1568` n `1149`
- 24h: commodity avg `-0.2415` n `13`; crypto_alt avg `1.2575` n `240`; crypto_major avg `-0.48` n `8`; equity avg `1.5664` n `170`; fx avg `-0.0481` n `6`; index avg `0.2132` n `27`; metal avg `0.0165` n `21`; unknown avg `281.4873` n `1108`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1204`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
