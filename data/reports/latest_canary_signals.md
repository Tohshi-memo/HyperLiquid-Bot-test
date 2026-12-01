# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T03:52:32.394772+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `0.0755` n `239`; crypto_major avg `0.0537` n `8`; equity avg `-0.0894` n `168`; fx avg `0.0139` n `6`; index avg `-0.0142` n `27`; metal avg `0.0884` n `21`; unknown avg `158.889` n `1265`
- 1h: commodity avg `0.197` n `13`; crypto_alt avg `-0.0478` n `239`; crypto_major avg `0.0779` n `8`; equity avg `-0.7052` n `168`; fx avg `0.0034` n `6`; index avg `-0.0634` n `27`; metal avg `0.0741` n `21`; unknown avg `0.2323` n `1255`
- 4h: commodity avg `0.3338` n `13`; crypto_alt avg `1.5687` n `239`; crypto_major avg `1.5315` n `8`; equity avg `0.2775` n `168`; fx avg `0.0201` n `6`; index avg `0.0852` n `27`; metal avg `0.1227` n `21`; unknown avg `1.6495` n `1209`
- 24h: commodity avg `-0.2745` n `13`; crypto_alt avg `2.7972` n `239`; crypto_major avg `1.4932` n `8`; equity avg `2.3188` n `168`; fx avg `-0.1601` n `6`; index avg `0.2542` n `27`; metal avg `-0.4193` n `21`; unknown avg `5.221` n `1043`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.048`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0469`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0453`, n `668`, weak_sample_signal
