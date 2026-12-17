# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T19:37:40.060755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0372` n `13`; crypto_alt avg `0.0229` n `240`; crypto_major avg `-0.1654` n `8`; equity avg `0.0926` n `170`; fx avg `0.005` n `6`; index avg `-0.0008` n `27`; metal avg `0.0365` n `21`; unknown avg `1.5053` n `1281`
- 1h: commodity avg `0.0425` n `13`; crypto_alt avg `0.0338` n `240`; crypto_major avg `-0.1489` n `8`; equity avg `0.0631` n `170`; fx avg `0.0173` n `6`; index avg `0.0017` n `27`; metal avg `0.0844` n `21`; unknown avg `1.0682` n `1259`
- 4h: commodity avg `0.0572` n `13`; crypto_alt avg `1.6686` n `240`; crypto_major avg `1.267` n `8`; equity avg `1.2142` n `170`; fx avg `0.0543` n `6`; index avg `0.1646` n `27`; metal avg `0.2896` n `21`; unknown avg `98.7365` n `1244`
- 24h: commodity avg `0.341` n `13`; crypto_alt avg `6.5125` n `240`; crypto_major avg `6.1473` n `8`; equity avg `5.6078` n `170`; fx avg `-0.1234` n `6`; index avg `0.5068` n `27`; metal avg `0.9384` n `21`; unknown avg `115.4796` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1952`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1879`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1796`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1639`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1569`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
