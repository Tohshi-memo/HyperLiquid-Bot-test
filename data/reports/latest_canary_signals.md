# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T08:52:46.735968+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0484` n `13`; crypto_alt avg `0.0517` n `240`; crypto_major avg `0.2306` n `8`; equity avg `0.0462` n `170`; fx avg `0.0155` n `6`; index avg `0.015` n `27`; metal avg `0.0299` n `21`; unknown avg `1.2146` n `1279`
- 1h: commodity avg `-0.1658` n `13`; crypto_alt avg `-0.1127` n `240`; crypto_major avg `-0.0249` n `8`; equity avg `0.494` n `170`; fx avg `0.0326` n `6`; index avg `0.055` n `27`; metal avg `0.0214` n `21`; unknown avg `0.3394` n `1191`
- 4h: commodity avg `-0.2251` n `13`; crypto_alt avg `-0.2041` n `240`; crypto_major avg `0.1566` n `8`; equity avg `0.4749` n `170`; fx avg `0.0397` n `6`; index avg `0.0589` n `27`; metal avg `0.0091` n `21`; unknown avg `0.4059` n `1149`
- 24h: commodity avg `-0.2644` n `13`; crypto_alt avg `1.1852` n `240`; crypto_major avg `-0.2929` n `8`; equity avg `1.5766` n `170`; fx avg `-0.0337` n `6`; index avg `0.2187` n `27`; metal avg `-0.0713` n `21`; unknown avg `281.7369` n `1108`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
