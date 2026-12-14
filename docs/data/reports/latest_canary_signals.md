# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T08:22:32.247294+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0927` n `13`; crypto_alt avg `-0.1742` n `240`; crypto_major avg `-0.2751` n `8`; equity avg `-0.1333` n `169`; fx avg `0.0109` n `6`; index avg `-0.0281` n `27`; metal avg `-0.1266` n `21`; unknown avg `-0.078` n `1231`
- 1h: commodity avg `0.072` n `13`; crypto_alt avg `-0.2985` n `240`; crypto_major avg `-0.2307` n `8`; equity avg `0.0012` n `169`; fx avg `-0.0105` n `6`; index avg `0.0049` n `27`; metal avg `-0.2469` n `21`; unknown avg `-0.0147` n `1199`
- 4h: commodity avg `0.0086` n `13`; crypto_alt avg `-0.1032` n `240`; crypto_major avg `0.2089` n `8`; equity avg `0.3044` n `169`; fx avg `-0.0095` n `6`; index avg `0.0167` n `27`; metal avg `-0.2018` n `21`; unknown avg `-0.009` n `1151`
- 24h: commodity avg `0.219` n `13`; crypto_alt avg `-0.458` n `240`; crypto_major avg `-1.0811` n `8`; equity avg `-0.6471` n `169`; fx avg `-0.0332` n `6`; index avg `-0.024` n `27`; metal avg `-0.549` n `21`; unknown avg `857.7542` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1283`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
