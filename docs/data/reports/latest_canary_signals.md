# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T10:37:25.624347+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `0.0815` n `239`; crypto_major avg `-0.0353` n `8`; equity avg `0.1636` n `168`; fx avg `-0.0005` n `6`; index avg `0.0149` n `27`; metal avg `0.0327` n `21`; unknown avg `0.3259` n `1265`
- 1h: commodity avg `-0.049` n `13`; crypto_alt avg `0.5095` n `239`; crypto_major avg `0.3309` n `8`; equity avg `0.2879` n `168`; fx avg `-0.0438` n `6`; index avg `0.032` n `27`; metal avg `0.0572` n `21`; unknown avg `9.5438` n `1257`
- 4h: commodity avg `-0.0679` n `13`; crypto_alt avg `0.1884` n `239`; crypto_major avg `-0.3866` n `8`; equity avg `-0.1536` n `168`; fx avg `-0.0107` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0657` n `21`; unknown avg `1.3486` n `1199`
- 24h: commodity avg `0.1924` n `13`; crypto_alt avg `2.8553` n `239`; crypto_major avg `3.2884` n `8`; equity avg `2.7703` n `168`; fx avg `-0.1298` n `6`; index avg `0.3818` n `27`; metal avg `0.0831` n `20`; unknown avg `371.4477` n `1022`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
