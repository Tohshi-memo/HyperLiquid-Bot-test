# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T19:52:28.040555+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0237` n `13`; crypto_alt avg `-0.1481` n `240`; crypto_major avg `-0.0606` n `8`; equity avg `0.0991` n `170`; fx avg `0.0159` n `6`; index avg `0.0182` n `27`; metal avg `-0.0131` n `21`; unknown avg `16.4076` n `1279`
- 1h: commodity avg `0.1031` n `13`; crypto_alt avg `-0.122` n `240`; crypto_major avg `-0.2081` n `8`; equity avg `0.0811` n `170`; fx avg `0.0382` n `6`; index avg `0.0109` n `27`; metal avg `0.0559` n `21`; unknown avg `7.8414` n `1261`
- 4h: commodity avg `0.1248` n `13`; crypto_alt avg `1.481` n `240`; crypto_major avg `0.9455` n `8`; equity avg `0.8983` n `170`; fx avg `0.0455` n `6`; index avg `0.1443` n `27`; metal avg `0.2125` n `21`; unknown avg `0.4334` n `1246`
- 24h: commodity avg `0.2803` n `13`; crypto_alt avg `6.1238` n `240`; crypto_major avg `5.6892` n `8`; equity avg `5.5687` n `170`; fx avg `-0.1062` n `6`; index avg `0.5281` n `27`; metal avg `0.9162` n `21`; unknown avg `4.9653` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1951`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1876`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1794`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1442`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0631`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
