# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T02:37:28.544394+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0037` n `13`; crypto_alt avg `-0.0186` n `240`; crypto_major avg `-0.0904` n `8`; equity avg `-0.0218` n `206`; fx avg `-0.0078` n `6`; index avg `0.0006` n `27`; metal avg `0.0024` n `21`; unknown avg `-0.089` n `1373`
- 1h: commodity avg `0.0006` n `13`; crypto_alt avg `-0.1462` n `240`; crypto_major avg `-0.3186` n `8`; equity avg `-0.0129` n `206`; fx avg `-0.0135` n `6`; index avg `-0.0032` n `27`; metal avg `0.0038` n `21`; unknown avg `0.5846` n `1353`
- 4h: commodity avg `-0.056` n `13`; crypto_alt avg `-0.1763` n `240`; crypto_major avg `-0.0682` n `8`; equity avg `0.0409` n `206`; fx avg `-0.0452` n `6`; index avg `0.0011` n `27`; metal avg `0.0138` n `21`; unknown avg `2.5938` n `1323`
- 24h: commodity avg `-0.0785` n `13`; crypto_alt avg `-1.7627` n `240`; crypto_major avg `-1.6059` n `8`; equity avg `0.3578` n `203`; fx avg `-0.0372` n `6`; index avg `-0.0145` n `27`; metal avg `0.0055` n `21`; unknown avg `102.1533` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
