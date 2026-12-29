# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T20:22:52.475853+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `0.0073` n `240`; crypto_major avg `0.0766` n `8`; equity avg `0.0282` n `206`; fx avg `0.0033` n `6`; index avg `0.0052` n `27`; metal avg `0.0361` n `21`; unknown avg `12.2974` n `1486`
- 1h: commodity avg `0.0066` n `13`; crypto_alt avg `0.3212` n `240`; crypto_major avg `0.4785` n `8`; equity avg `0.058` n `206`; fx avg `0.0008` n `6`; index avg `0.0086` n `27`; metal avg `0.0231` n `21`; unknown avg `0.8361` n `1436`
- 4h: commodity avg `-0.2606` n `13`; crypto_alt avg `-0.6792` n `240`; crypto_major avg `-0.8274` n `8`; equity avg `-0.6653` n `206`; fx avg `-0.0781` n `6`; index avg `-0.0436` n `27`; metal avg `-0.1964` n `21`; unknown avg `21.8553` n `1336`
- 24h: commodity avg `-0.4502` n `13`; crypto_alt avg `0.3123` n `240`; crypto_major avg `-1.804` n `8`; equity avg `-0.9616` n `206`; fx avg `-0.1938` n `6`; index avg `-0.0863` n `27`; metal avg `-0.2862` n `21`; unknown avg `0.9753` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
