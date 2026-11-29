# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T13:22:24.247649+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7526` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0114` n `13`; crypto_alt avg `0.7665` n `239`; crypto_major avg `1.0547` n `8`; equity avg `0.1802` n `168`; fx avg `-0.0055` n `6`; index avg `0.0106` n `27`; metal avg `0.0299` n `20`; unknown avg `8.8681` n `1265`
- 1h: commodity avg `-0.046` n `13`; crypto_alt avg `1.1556` n `239`; crypto_major avg `1.3624` n `8`; equity avg `0.3218` n `168`; fx avg `-0.0083` n `6`; index avg `0.0289` n `27`; metal avg `0.0358` n `20`; unknown avg `11.8951` n `1260`
- 4h: commodity avg `-0.0423` n `13`; crypto_alt avg `1.3081` n `239`; crypto_major avg `1.7795` n `8`; equity avg `0.7689` n `168`; fx avg `-0.0068` n `6`; index avg `0.0863` n `27`; metal avg `0.0269` n `20`; unknown avg `276.6941` n `1166`
- 24h: commodity avg `0.0287` n `13`; crypto_alt avg `-0.8512` n `239`; crypto_major avg `0.7028` n `8`; equity avg `1.0417` n `168`; fx avg `0.0183` n `6`; index avg `0.1361` n `27`; metal avg `-0.033` n `20`; unknown avg `51.948` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
