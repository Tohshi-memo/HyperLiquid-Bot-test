# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T00:07:59.679351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0346` n `13`; crypto_alt avg `0.0917` n `240`; crypto_major avg `0.1637` n `8`; equity avg `-0.0529` n `206`; fx avg `0.0374` n `6`; index avg `0.0016` n `27`; metal avg `-0.0233` n `21`; unknown avg `0.2038` n `1466`
- 1h: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.0888` n `240`; crypto_major avg `-0.0503` n `8`; equity avg `-0.0961` n `206`; fx avg `0.0381` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0401` n `21`; unknown avg `0.1039` n `1452`
- 4h: commodity avg `0.0283` n `13`; crypto_alt avg `0.3671` n `240`; crypto_major avg `0.3569` n `8`; equity avg `-0.2054` n `206`; fx avg `0.0243` n `6`; index avg `-0.0114` n `27`; metal avg `0.0274` n `21`; unknown avg `-0.077` n `1236`
- 24h: commodity avg `-0.2681` n `13`; crypto_alt avg `-0.21` n `240`; crypto_major avg `-2.0462` n `8`; equity avg `-1.5355` n `206`; fx avg `-0.1567` n `6`; index avg `-0.1249` n `27`; metal avg `-0.3724` n `21`; unknown avg `0.4964` n `1096`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1611`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1419`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1062`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
