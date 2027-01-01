# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T01:37:51.779680+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0224` n `13`; crypto_alt avg `-0.0976` n `240`; crypto_major avg `-0.0373` n `8`; equity avg `-0.003` n `212`; fx avg `0.0005` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0346` n `21`; unknown avg `0.3076` n `1505`
- 1h: commodity avg `0.0527` n `13`; crypto_alt avg `-0.0384` n `240`; crypto_major avg `-0.3929` n `8`; equity avg `0.0539` n `212`; fx avg `0.0003` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0653` n `21`; unknown avg `0.0996` n `1477`
- 4h: commodity avg `0.0417` n `13`; crypto_alt avg `-0.0888` n `240`; crypto_major avg `-0.5766` n `8`; equity avg `-0.0659` n `212`; fx avg `0.0255` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0755` n `21`; unknown avg `0.3917` n `1350`
- 24h: commodity avg `0.4863` n `13`; crypto_alt avg `-2.3532` n `240`; crypto_major avg `-2.1058` n `8`; equity avg `-1.2592` n `212`; fx avg `-0.0793` n `6`; index avg `-0.1268` n `27`; metal avg `1.1744` n `21`; unknown avg `0.1334` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
