# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T07:07:45.697443+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0828` n `13`; crypto_alt avg `0.0148` n `240`; crypto_major avg `0.0177` n `8`; equity avg `0.099` n `170`; fx avg `-0.0154` n `6`; index avg `0.0073` n `27`; metal avg `-0.0259` n `21`; unknown avg `-0.1032` n `1259`
- 1h: commodity avg `-0.2099` n `13`; crypto_alt avg `-0.1176` n `240`; crypto_major avg `0.1689` n `8`; equity avg `0.1162` n `170`; fx avg `-0.0226` n `6`; index avg `0.0032` n `27`; metal avg `-0.0537` n `21`; unknown avg `-0.3114` n `1253`
- 4h: commodity avg `-0.2558` n `13`; crypto_alt avg `-0.0429` n `240`; crypto_major avg `0.1787` n `8`; equity avg `0.7439` n `170`; fx avg `-0.0681` n `6`; index avg `0.0586` n `27`; metal avg `-0.0197` n `21`; unknown avg `0.1474` n `1225`
- 24h: commodity avg `-0.1973` n `13`; crypto_alt avg `-1.9313` n `240`; crypto_major avg `-0.8412` n `8`; equity avg `1.1059` n `170`; fx avg `-0.1299` n `6`; index avg `0.0969` n `27`; metal avg `0.0482` n `21`; unknown avg `1.0274` n `974`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0561`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0547`, n `668`, weak_sample_signal
