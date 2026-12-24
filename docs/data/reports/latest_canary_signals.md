# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T05:37:34.393339+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0132` n `13`; crypto_alt avg `0.2946` n `240`; crypto_major avg `0.2096` n `8`; equity avg `0.1017` n `196`; fx avg `-0.0074` n `6`; index avg `0.0185` n `27`; metal avg `0.0364` n `21`; unknown avg `1.6972` n `1364`
- 1h: commodity avg `0.0617` n `13`; crypto_alt avg `0.4539` n `240`; crypto_major avg `0.451` n `8`; equity avg `0.2341` n `196`; fx avg `-0.0165` n `6`; index avg `0.0371` n `27`; metal avg `0.0819` n `21`; unknown avg `3.0051` n `1334`
- 4h: commodity avg `-0.1218` n `13`; crypto_alt avg `0.0794` n `240`; crypto_major avg `0.6427` n `8`; equity avg `0.1838` n `196`; fx avg `0.0178` n `6`; index avg `0.0194` n `27`; metal avg `0.3427` n `21`; unknown avg `1.7296` n `1314`
- 24h: commodity avg `-0.6872` n `13`; crypto_alt avg `1.5651` n `240`; crypto_major avg `1.7908` n `8`; equity avg `2.3177` n `196`; fx avg `-0.0373` n `6`; index avg `0.2168` n `27`; metal avg `0.8138` n `21`; unknown avg `4.9335` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
