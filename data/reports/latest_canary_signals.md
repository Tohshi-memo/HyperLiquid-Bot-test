# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T19:07:29.328964+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0883` n `13`; crypto_alt avg `-0.0006` n `240`; crypto_major avg `-0.051` n `8`; equity avg `-0.073` n `170`; fx avg `0.0125` n `6`; index avg `-0.018` n `27`; metal avg `-0.0184` n `21`; unknown avg `8.815` n `1261`
- 1h: commodity avg `-0.0123` n `13`; crypto_alt avg `0.057` n `240`; crypto_major avg `-0.3068` n `8`; equity avg `0.0921` n `170`; fx avg `0.0003` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0669` n `21`; unknown avg `6.6725` n `1259`
- 4h: commodity avg `0.1091` n `13`; crypto_alt avg `1.2245` n `240`; crypto_major avg `0.5327` n `8`; equity avg `0.8606` n `170`; fx avg `0.0527` n `6`; index avg `0.1382` n `27`; metal avg `0.2105` n `21`; unknown avg `0.1541` n `1244`
- 24h: commodity avg `0.2983` n `13`; crypto_alt avg `5.9561` n `240`; crypto_major avg `5.8675` n `8`; equity avg `5.5572` n `170`; fx avg `-0.1316` n `6`; index avg `0.5068` n `27`; metal avg `0.864` n `21`; unknown avg `4.8494` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1931`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1881`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1798`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1631`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1579`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
