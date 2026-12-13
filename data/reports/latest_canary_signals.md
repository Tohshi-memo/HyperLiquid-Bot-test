# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T03:07:32.566301+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.0215` n `240`; crypto_major avg `0.2433` n `8`; equity avg `0.0369` n `169`; fx avg `0.0009` n `6`; index avg `0.0045` n `27`; metal avg `0.0162` n `21`; unknown avg `-0.0984` n `1262`
- 1h: commodity avg `0.0111` n `13`; crypto_alt avg `0.3237` n `240`; crypto_major avg `0.5132` n `8`; equity avg `0.0819` n `169`; fx avg `0.0021` n `6`; index avg `0.0027` n `27`; metal avg `0.0207` n `21`; unknown avg `0.4254` n `1260`
- 4h: commodity avg `0.0015` n `13`; crypto_alt avg `0.7655` n `240`; crypto_major avg `0.5353` n `8`; equity avg `0.1475` n `169`; fx avg `0.0068` n `6`; index avg `0.0153` n `27`; metal avg `0.0139` n `21`; unknown avg `1.8683` n `1250`
- 24h: commodity avg `0.0282` n `13`; crypto_alt avg `0.2621` n `240`; crypto_major avg `0.9611` n `8`; equity avg `0.2948` n `169`; fx avg `0.0311` n `6`; index avg `-0.0016` n `27`; metal avg `0.0236` n `21`; unknown avg `110.1837` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1571`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
