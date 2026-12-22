# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T17:22:38.859323+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.029` n `13`; crypto_alt avg `-0.157` n `240`; crypto_major avg `-0.2538` n `8`; equity avg `-0.058` n `188`; fx avg `-0.0008` n `6`; index avg `-0.0072` n `27`; metal avg `-0.056` n `21`; unknown avg `-0.1709` n `1364`
- 1h: commodity avg `-0.0639` n `13`; crypto_alt avg `-0.2456` n `240`; crypto_major avg `-0.3507` n `8`; equity avg `-0.3172` n `188`; fx avg `0.0134` n `6`; index avg `-0.0132` n `27`; metal avg `-0.045` n `21`; unknown avg `0.0055` n `1352`
- 4h: commodity avg `-0.0992` n `13`; crypto_alt avg `-0.4945` n `240`; crypto_major avg `-0.3008` n `8`; equity avg `-0.4855` n `188`; fx avg `-0.0385` n `6`; index avg `0.0183` n `27`; metal avg `0.0954` n `21`; unknown avg `-0.6386` n `1334`
- 24h: commodity avg `0.8939` n `13`; crypto_alt avg `-1.2665` n `240`; crypto_major avg `-0.8489` n `8`; equity avg `-2.9826` n `188`; fx avg `0.0662` n `6`; index avg `-0.203` n `27`; metal avg `-0.3326` n `21`; unknown avg `0.8435` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
