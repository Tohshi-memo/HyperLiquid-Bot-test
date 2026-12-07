# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T05:22:34.074906+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.3731` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.1806` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0217` n `13`; crypto_alt avg `0.2761` n `240`; crypto_major avg `0.2567` n `8`; equity avg `-0.0334` n `169`; fx avg `-0.0287` n `6`; index avg `-0.021` n `27`; metal avg `-0.0311` n `21`; unknown avg `5.2818` n `1266`
- 1h: commodity avg `0.0414` n `13`; crypto_alt avg `1.0696` n `240`; crypto_major avg `1.0249` n `8`; equity avg `0.0228` n `169`; fx avg `-0.0231` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0358` n `21`; unknown avg `18.1624` n `1254`
- 4h: commodity avg `0.2662` n `13`; crypto_alt avg `1.4589` n `240`; crypto_major avg `2.2151` n `8`; equity avg `0.0345` n `169`; fx avg `-0.0515` n `6`; index avg `0.0281` n `27`; metal avg `-0.158` n `21`; unknown avg `18.8149` n `1225`
- 24h: commodity avg `0.2577` n `13`; crypto_alt avg `5.2158` n `240`; crypto_major avg `5.6475` n `8`; equity avg `-0.0546` n `169`; fx avg `-0.112` n `6`; index avg `0.0197` n `27`; metal avg `-0.0201` n `21`; unknown avg `312.3476` n `1015`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
