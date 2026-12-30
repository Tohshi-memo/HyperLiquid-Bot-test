# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T04:07:30.606598+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0587` n `13`; crypto_alt avg `-0.0806` n `240`; crypto_major avg `-0.2805` n `8`; equity avg `-0.0967` n `206`; fx avg `0.0029` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0255` n `21`; unknown avg `0.2035` n `1462`
- 1h: commodity avg `-0.1134` n `13`; crypto_alt avg `-0.4737` n `240`; crypto_major avg `-0.6484` n `8`; equity avg `-0.232` n `206`; fx avg `-0.0231` n `6`; index avg `-0.0068` n `27`; metal avg `-0.1176` n `21`; unknown avg `3.7346` n `1464`
- 4h: commodity avg `-0.1366` n `13`; crypto_alt avg `-0.2509` n `240`; crypto_major avg `-0.532` n `8`; equity avg `0.0993` n `206`; fx avg `0.0051` n `6`; index avg `0.0469` n `27`; metal avg `-0.0241` n `21`; unknown avg `169.0034` n `1466`
- 24h: commodity avg `-0.5557` n `13`; crypto_alt avg `-1.2806` n `240`; crypto_major avg `-2.9516` n `8`; equity avg `-1.6694` n `206`; fx avg `-0.1025` n `6`; index avg `-0.0922` n `27`; metal avg `-0.6326` n `21`; unknown avg `3.0287` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1464`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
