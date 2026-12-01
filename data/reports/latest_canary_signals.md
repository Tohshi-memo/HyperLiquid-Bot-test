# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T15:52:33.152190+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0425` n `13`; crypto_alt avg `0.1564` n `240`; crypto_major avg `0.0971` n `8`; equity avg `0.2401` n `168`; fx avg `0.0208` n `6`; index avg `0.0318` n `27`; metal avg `-0.0418` n `21`; unknown avg `17.1282` n `1266`
- 1h: commodity avg `0.1071` n `13`; crypto_alt avg `0.0562` n `240`; crypto_major avg `-0.3036` n `8`; equity avg `0.424` n `168`; fx avg `-0.0076` n `6`; index avg `0.0276` n `27`; metal avg `-0.2436` n `21`; unknown avg `17.4142` n `1260`
- 4h: commodity avg `0.9746` n `13`; crypto_alt avg `-0.0788` n `240`; crypto_major avg `-0.4879` n `8`; equity avg `0.4347` n `168`; fx avg `-0.0731` n `6`; index avg `0.0015` n `27`; metal avg `-0.4167` n `21`; unknown avg `20.606` n `1250`
- 24h: commodity avg `0.8718` n `13`; crypto_alt avg `3.7688` n `240`; crypto_major avg `3.2285` n `8`; equity avg `3.2517` n `168`; fx avg `0.0624` n `6`; index avg `0.2423` n `27`; metal avg `-0.0292` n `21`; unknown avg `45.711` n `1120`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0507`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0499`, n `668`, weak_sample_signal
