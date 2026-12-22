# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T20:08:01.245784+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `0.6578` n `240`; crypto_major avg `0.7335` n `8`; equity avg `-0.0793` n `188`; fx avg `-0.0011` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0393` n `21`; unknown avg `0.7053` n `1332`
- 1h: commodity avg `0.0822` n `13`; crypto_alt avg `0.7247` n `240`; crypto_major avg `1.0097` n `8`; equity avg `-0.2234` n `188`; fx avg `0.0066` n `6`; index avg `-0.0223` n `27`; metal avg `-0.0269` n `21`; unknown avg `1.3023` n `1336`
- 4h: commodity avg `-0.099` n `13`; crypto_alt avg `0.3078` n `240`; crypto_major avg `0.907` n `8`; equity avg `0.0227` n `188`; fx avg `0.0099` n `6`; index avg `0.0165` n `27`; metal avg `-0.113` n `21`; unknown avg `1.2964` n `1334`
- 24h: commodity avg `0.8462` n `13`; crypto_alt avg `-0.1823` n `240`; crypto_major avg `1.0967` n `8`; equity avg `-2.6106` n `188`; fx avg `0.0731` n `6`; index avg `-0.2123` n `27`; metal avg `-0.2584` n `21`; unknown avg `0.8528` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1295`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0716`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
