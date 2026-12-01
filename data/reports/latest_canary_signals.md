# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T20:07:42.242935+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0148` n `13`; crypto_alt avg `-0.0508` n `240`; crypto_major avg `-0.1693` n `8`; equity avg `-0.1286` n `168`; fx avg `-0.0111` n `6`; index avg `-0.0022` n `27`; metal avg `0.003` n `21`; unknown avg `4.2064` n `1244`
- 1h: commodity avg `-0.0688` n `13`; crypto_alt avg `-0.5023` n `240`; crypto_major avg `-0.3874` n `8`; equity avg `-0.0468` n `168`; fx avg `-0.0137` n `6`; index avg `0.0111` n `27`; metal avg `0.0437` n `21`; unknown avg `5.498` n `1250`
- 4h: commodity avg `-0.2081` n `13`; crypto_alt avg `-0.6643` n `240`; crypto_major avg `-0.4467` n `8`; equity avg `0.2006` n `168`; fx avg `0.0309` n `6`; index avg `0.0222` n `27`; metal avg `0.1169` n `21`; unknown avg `3.8755` n `1210`
- 24h: commodity avg `1.2447` n `13`; crypto_alt avg `3.456` n `240`; crypto_major avg `3.618` n `8`; equity avg `3.1503` n `168`; fx avg `0.0836` n `6`; index avg `0.2513` n `27`; metal avg `0.1224` n `21`; unknown avg `45.867` n `1082`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
