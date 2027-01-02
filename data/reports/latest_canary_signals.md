# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T22:07:30.196888+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.44` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1147` n `13`; crypto_alt avg `-0.056` n `240`; crypto_major avg `0.0246` n `8`; equity avg `0.0029` n `212`; fx avg `0.0` n `6`; index avg `0.0007` n `27`; metal avg `0.0175` n `21`; unknown avg `0.4505` n `1502`
- 1h: commodity avg `0.1856` n `13`; crypto_alt avg `-0.23` n `240`; crypto_major avg `0.0999` n `8`; equity avg `0.0031` n `212`; fx avg `-0.0059` n `6`; index avg `-0.0085` n `27`; metal avg `0.0068` n `21`; unknown avg `0.6382` n `1500`
- 4h: commodity avg `0.243` n `13`; crypto_alt avg `-0.3095` n `240`; crypto_major avg `0.0809` n `8`; equity avg `0.0644` n `212`; fx avg `-0.0117` n `6`; index avg `0.0143` n `27`; metal avg `0.0073` n `21`; unknown avg `0.3925` n `1276`
- 24h: commodity avg `2.1533` n `13`; crypto_alt avg `-2.7747` n `240`; crypto_major avg `-1.4638` n `8`; equity avg `-1.7682` n `212`; fx avg `-0.0435` n `6`; index avg `-0.2677` n `27`; metal avg `-0.1618` n `21`; unknown avg `155.8777` n `1049`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2209`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1714`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1505`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1248`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
