# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T03:07:32.713849+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `0.118` n `240`; crypto_major avg `0.0687` n `8`; equity avg `0.0745` n `206`; fx avg `-0.0012` n `6`; index avg `0.0087` n `27`; metal avg `0.0065` n `21`; unknown avg `-0.0686` n `1482`
- 1h: commodity avg `0.1245` n `13`; crypto_alt avg `0.3602` n `240`; crypto_major avg `0.2028` n `8`; equity avg `0.0612` n `206`; fx avg `-0.0066` n `6`; index avg `-0.0027` n `27`; metal avg `0.1025` n `21`; unknown avg `1.3337` n `1480`
- 4h: commodity avg `-0.0331` n `13`; crypto_alt avg `0.1277` n `240`; crypto_major avg `0.0668` n `8`; equity avg `0.2336` n `206`; fx avg `0.0664` n `6`; index avg `0.042` n `27`; metal avg `0.0537` n `21`; unknown avg `1.6785` n `1452`
- 24h: commodity avg `-0.5103` n `13`; crypto_alt avg `-0.477` n `240`; crypto_major avg `-1.9696` n `8`; equity avg `-1.345` n `206`; fx avg `-0.1043` n `6`; index avg `-0.0843` n `27`; metal avg `-0.4109` n `21`; unknown avg `2.3372` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
