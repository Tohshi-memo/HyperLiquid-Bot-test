# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T02:52:25.902250+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1117` n `13`; crypto_alt avg `0.0175` n `240`; crypto_major avg `0.0931` n `8`; equity avg `-0.1121` n `206`; fx avg `-0.0` n `6`; index avg `-0.0143` n `27`; metal avg `0.0038` n `21`; unknown avg `0.982` n `1506`
- 1h: commodity avg `0.0572` n `13`; crypto_alt avg `-0.1267` n `240`; crypto_major avg `-0.2886` n `8`; equity avg `-0.2402` n `206`; fx avg `-0.0062` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0318` n `21`; unknown avg `168.9253` n `1482`
- 4h: commodity avg `-0.0399` n `13`; crypto_alt avg `-0.0567` n `240`; crypto_major avg `-0.1228` n `8`; equity avg `0.2078` n `206`; fx avg `0.0473` n `6`; index avg `0.0396` n `27`; metal avg `-0.0169` n `21`; unknown avg `1.6375` n `1444`
- 24h: commodity avg `-0.504` n `13`; crypto_alt avg `-0.6863` n `240`; crypto_major avg `-2.1543` n `8`; equity avg `-1.3764` n `206`; fx avg `-0.098` n `6`; index avg `-0.094` n `27`; metal avg `-0.4505` n `21`; unknown avg `2.7653` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
