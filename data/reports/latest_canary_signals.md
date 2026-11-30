# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T20:52:29.085645+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0134` n `13`; crypto_alt avg `0.1703` n `239`; crypto_major avg `0.2118` n `8`; equity avg `0.3056` n `168`; fx avg `0.0129` n `6`; index avg `0.0233` n `27`; metal avg `0.034` n `21`; unknown avg `10.4632` n `1267`
- 1h: commodity avg `0.061` n `13`; crypto_alt avg `0.5194` n `239`; crypto_major avg `0.4306` n `8`; equity avg `0.1882` n `168`; fx avg `-0.0096` n `6`; index avg `0.0291` n `27`; metal avg `0.0087` n `21`; unknown avg `11.7523` n `1253`
- 4h: commodity avg `-0.2713` n `13`; crypto_alt avg `0.2844` n `239`; crypto_major avg `0.0094` n `8`; equity avg `0.7416` n `168`; fx avg `0.0049` n `6`; index avg `0.1037` n `27`; metal avg `0.0601` n `21`; unknown avg `6.8202` n `1255`
- 24h: commodity avg `-0.4322` n `13`; crypto_alt avg `-0.6791` n `239`; crypto_major avg `-1.274` n `8`; equity avg `2.0518` n `168`; fx avg `-0.2636` n `6`; index avg `0.2758` n `27`; metal avg `-0.4256` n `21`; unknown avg `110.8222` n `1027`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0598`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0487`, n `668`, weak_sample_signal
