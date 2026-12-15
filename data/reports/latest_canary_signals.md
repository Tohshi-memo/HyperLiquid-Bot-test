# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T22:22:44.175060+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0039` n `13`; crypto_alt avg `0.1116` n `240`; crypto_major avg `0.1577` n `8`; equity avg `0.135` n `169`; fx avg `-0.0063` n `6`; index avg `0.0087` n `27`; metal avg `0.0023` n `21`; unknown avg `0.0839` n `1278`
- 1h: commodity avg `0.0168` n `13`; crypto_alt avg `0.0219` n `240`; crypto_major avg `-0.1893` n `8`; equity avg `-0.0921` n `169`; fx avg `-0.0094` n `6`; index avg `-0.0087` n `27`; metal avg `-0.0254` n `21`; unknown avg `0.3603` n `1248`
- 4h: commodity avg `0.1431` n `13`; crypto_alt avg `-0.1054` n `240`; crypto_major avg `-0.7734` n `8`; equity avg `-0.9749` n `169`; fx avg `-0.0492` n `6`; index avg `-0.136` n `27`; metal avg `-0.1689` n `21`; unknown avg `0.8082` n `1218`
- 24h: commodity avg `-0.2291` n `13`; crypto_alt avg `-0.6963` n `240`; crypto_major avg `-0.88` n `8`; equity avg `-0.9432` n `169`; fx avg `0.2192` n `6`; index avg `-0.2531` n `27`; metal avg `0.3726` n `21`; unknown avg `69.0049` n `1131`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1469`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
