# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T06:52:50.991507+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0129` n `13`; crypto_alt avg `-0.1693` n `240`; crypto_major avg `-0.1524` n `8`; equity avg `-0.0214` n `198`; fx avg `-0.0081` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0016` n `21`; unknown avg `1.473` n `1364`
- 1h: commodity avg `0.0196` n `13`; crypto_alt avg `-0.1684` n `240`; crypto_major avg `-0.0469` n `8`; equity avg `0.0359` n `198`; fx avg `-0.0079` n `6`; index avg `0.0001` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.8014` n `1320`
- 4h: commodity avg `-0.0065` n `13`; crypto_alt avg `0.1931` n `240`; crypto_major avg `0.4853` n `8`; equity avg `-0.0696` n `198`; fx avg `0.0044` n `6`; index avg `-0.0201` n `27`; metal avg `0.009` n `21`; unknown avg `1.0808` n `1306`
- 24h: commodity avg `-0.4018` n `13`; crypto_alt avg `2.0488` n `240`; crypto_major avg `2.4535` n `8`; equity avg `0.6264` n `198`; fx avg `0.022` n `6`; index avg `0.0023` n `27`; metal avg `-0.105` n `21`; unknown avg `2.1779` n `1126`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
