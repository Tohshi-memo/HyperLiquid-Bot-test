# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T14:22:49.676563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `-0.151` n `240`; crypto_major avg `-0.1443` n `8`; equity avg `-0.0921` n `198`; fx avg `-0.0032` n `6`; index avg `-0.0121` n `27`; metal avg `-0.0032` n `21`; unknown avg `1.7704` n `1372`
- 1h: commodity avg `0.0052` n `13`; crypto_alt avg `0.0602` n `240`; crypto_major avg `0.3365` n `8`; equity avg `-0.0486` n `198`; fx avg `-0.0106` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0058` n `21`; unknown avg `-0.6466` n `1354`
- 4h: commodity avg `0.2331` n `13`; crypto_alt avg `-0.9279` n `240`; crypto_major avg `-0.7773` n `8`; equity avg `-0.0983` n `198`; fx avg `-0.0299` n `6`; index avg `-0.0095` n `27`; metal avg `0.0144` n `21`; unknown avg `2.1882` n `1334`
- 24h: commodity avg `0.1059` n `13`; crypto_alt avg `0.4207` n `240`; crypto_major avg `1.3457` n `8`; equity avg `0.01` n `198`; fx avg `-0.0291` n `6`; index avg `-0.0591` n `27`; metal avg `0.0714` n `21`; unknown avg `7.9242` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
