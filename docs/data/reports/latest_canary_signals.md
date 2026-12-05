# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T23:07:23.706169+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.5926` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.585` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `-0.3287` n `240`; crypto_major avg `-0.4583` n `8`; equity avg `-0.2576` n `169`; fx avg `0.0048` n `6`; index avg `-0.0201` n `27`; metal avg `-0.0064` n `21`; unknown avg `-0.0859` n `1241`
- 1h: commodity avg `-0.013` n `13`; crypto_alt avg `-0.933` n `240`; crypto_major avg `-1.6173` n `8`; equity avg `-0.4113` n `169`; fx avg `-0.0153` n `6`; index avg `-0.0323` n `27`; metal avg `-0.0247` n `21`; unknown avg `164.9872` n `1239`
- 4h: commodity avg `0.0262` n `13`; crypto_alt avg `1.1626` n `240`; crypto_major avg `0.2872` n `8`; equity avg `-0.195` n `169`; fx avg `0.0469` n `6`; index avg `-0.0433` n `27`; metal avg `0.0053` n `21`; unknown avg `2.3142` n `1179`
- 24h: commodity avg `-0.0123` n `13`; crypto_alt avg `3.1755` n `240`; crypto_major avg `0.7848` n `8`; equity avg `0.4796` n `169`; fx avg `0.0604` n `6`; index avg `0.0413` n `27`; metal avg `0.0768` n `21`; unknown avg `249.3495` n `1048`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
