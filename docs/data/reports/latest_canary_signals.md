# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T06:52:29.146800+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.
- polymarket_volume_spike: score `3.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.2577` n `240`; crypto_major avg `-0.1618` n `8`; equity avg `-0.1385` n `212`; fx avg `-0.0001` n `6`; index avg `-0.0087` n `27`; metal avg `-0.0307` n `21`; unknown avg `0.2243` n `1505`
- 1h: commodity avg `0.0672` n `13`; crypto_alt avg `-0.1048` n `240`; crypto_major avg `0.0584` n `8`; equity avg `-0.2389` n `212`; fx avg `0.0014` n `6`; index avg `-0.0482` n `27`; metal avg `0.0181` n `21`; unknown avg `3.1528` n `1455`
- 4h: commodity avg `0.4846` n `13`; crypto_alt avg `-0.4569` n `240`; crypto_major avg `-0.4511` n `8`; equity avg `-0.8014` n `212`; fx avg `0.0137` n `6`; index avg `-0.0913` n `27`; metal avg `0.0175` n `21`; unknown avg `3.0082` n `1431`
- 24h: commodity avg `1.674` n `13`; crypto_alt avg `-4.4346` n `240`; crypto_major avg `-3.8513` n `8`; equity avg `-1.9743` n `212`; fx avg `-0.0197` n `6`; index avg `-0.2748` n `27`; metal avg `-0.2101` n `21`; unknown avg `1.9122` n `1111`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2423`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.152`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
