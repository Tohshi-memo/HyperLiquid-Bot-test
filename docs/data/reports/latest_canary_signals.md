# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T04:52:32.832532+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `74.54` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `-0.0746` n `240`; crypto_major avg `-0.0681` n `8`; equity avg `0.0172` n `198`; fx avg `0.002` n `6`; index avg `-0.0` n `27`; metal avg `0.0018` n `21`; unknown avg `0.4651` n `1366`
- 1h: commodity avg `-0.0368` n `13`; crypto_alt avg `-0.0849` n `240`; crypto_major avg `-0.1646` n `8`; equity avg `0.018` n `198`; fx avg `0.0003` n `6`; index avg `0.0035` n `27`; metal avg `0.0094` n `21`; unknown avg `0.0277` n `1334`
- 4h: commodity avg `-0.0956` n `13`; crypto_alt avg `-0.0056` n `240`; crypto_major avg `0.0055` n `8`; equity avg `-0.1801` n `198`; fx avg `-0.0029` n `6`; index avg `-0.0076` n `27`; metal avg `-0.0064` n `21`; unknown avg `-0.4056` n `1338`
- 24h: commodity avg `-0.4722` n `13`; crypto_alt avg `2.3611` n `240`; crypto_major avg `2.4094` n `8`; equity avg `0.7626` n `198`; fx avg `0.0362` n `6`; index avg `0.0175` n `27`; metal avg `0.0679` n `21`; unknown avg `0.3171` n `1104`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1369`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1143`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1008`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0838`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0836`, n `669`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0823`, n `669`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0667`, n `669`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0653`, n `669`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0564`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0555`, n `669`, weak_sample_signal
