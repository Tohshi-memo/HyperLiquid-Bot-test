# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T10:52:37.079845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.0111` n `240`; crypto_major avg `-0.0668` n `8`; equity avg `-0.0959` n `206`; fx avg `0.0017` n `6`; index avg `0.0009` n `27`; metal avg `0.0002` n `21`; unknown avg `-0.0394` n `1371`
- 1h: commodity avg `-0.0029` n `13`; crypto_alt avg `-0.0578` n `240`; crypto_major avg `-0.025` n `8`; equity avg `-0.0215` n `206`; fx avg `0.001` n `6`; index avg `0.0088` n `27`; metal avg `0.0021` n `21`; unknown avg `1.9064` n `1351`
- 4h: commodity avg `-0.017` n `13`; crypto_alt avg `0.34` n `240`; crypto_major avg `0.353` n `8`; equity avg `-0.0202` n `206`; fx avg `0.0061` n `6`; index avg `0.0149` n `27`; metal avg `0.0166` n `21`; unknown avg `3.4331` n `1301`
- 24h: commodity avg `-0.0709` n `13`; crypto_alt avg `0.3776` n `240`; crypto_major avg `0.3262` n `8`; equity avg `0.4767` n `203`; fx avg `-0.012` n `6`; index avg `0.0144` n `27`; metal avg `0.0549` n `21`; unknown avg `155.0214` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
