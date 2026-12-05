# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T20:07:31.064404+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.6749` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.6584` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.8963` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.26` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0161` n `13`; crypto_alt avg `0.9745` n `240`; crypto_major avg `1.0958` n `8`; equity avg `0.2118` n `169`; fx avg `-0.0013` n `6`; index avg `0.0123` n `27`; metal avg `0.0139` n `21`; unknown avg `3.1773` n `1229`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.7387` n `240`; crypto_major avg `0.7992` n `8`; equity avg `0.0435` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0209` n `27`; metal avg `0.0124` n `21`; unknown avg `2.4962` n `1231`
- 4h: commodity avg `0.0068` n `13`; crypto_alt avg `3.3492` n `240`; crypto_major avg `3.6817` n `8`; equity avg `0.7854` n `169`; fx avg `-0.0031` n `6`; index avg `0.0592` n `27`; metal avg `0.0233` n `21`; unknown avg `67.1277` n `1195`
- 24h: commodity avg `-0.1253` n `13`; crypto_alt avg `-8.2859` n `240`; crypto_major avg `-8.6392` n `8`; equity avg `-0.9658` n `169`; fx avg `-0.0113` n `6`; index avg `-0.0922` n `27`; metal avg `-0.0874` n `21`; unknown avg `244.7491` n `1019`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0937`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
