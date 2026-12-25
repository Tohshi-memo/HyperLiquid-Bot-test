# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T08:07:33.861185+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `0.1041` n `240`; crypto_major avg `0.0909` n `8`; equity avg `-0.0456` n `198`; fx avg `0.0125` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0018` n `21`; unknown avg `-0.1481` n `1296`
- 1h: commodity avg `0.0108` n `13`; crypto_alt avg `0.474` n `240`; crypto_major avg `0.1739` n `8`; equity avg `-0.0691` n `198`; fx avg `0.0152` n `6`; index avg `-0.0054` n `27`; metal avg `0.01` n `21`; unknown avg `17.8325` n `1296`
- 4h: commodity avg `0.0339` n `13`; crypto_alt avg `0.7861` n `240`; crypto_major avg `0.7645` n `8`; equity avg `-0.0367` n `198`; fx avg `0.0194` n `6`; index avg `-0.0224` n `27`; metal avg `0.0227` n `21`; unknown avg `19.4847` n `1272`
- 24h: commodity avg `-0.2917` n `13`; crypto_alt avg `1.9091` n `240`; crypto_major avg `1.987` n `8`; equity avg `0.3742` n `198`; fx avg `0.0192` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0846` n `21`; unknown avg `180.9038` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1279`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
