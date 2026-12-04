# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T03:37:36.353637+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.8134` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `1.578` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0155` n `13`; crypto_alt avg `0.3713` n `240`; crypto_major avg `0.4311` n `8`; equity avg `0.1433` n `169`; fx avg `-0.0097` n `6`; index avg `-0.0151` n `27`; metal avg `0.0654` n `21`; unknown avg `4.4285` n `1267`
- 1h: commodity avg `-0.0472` n `13`; crypto_alt avg `0.352` n `240`; crypto_major avg `0.5892` n `8`; equity avg `-0.9888` n `169`; fx avg `-0.0192` n `6`; index avg `-0.1358` n `27`; metal avg `-0.1767` n `21`; unknown avg `1.7077` n `1257`
- 4h: commodity avg `-0.1688` n `13`; crypto_alt avg `-0.7517` n `240`; crypto_major avg `-0.6338` n `8`; equity avg `-2.4472` n `169`; fx avg `-0.0532` n `6`; index avg `-0.3056` n `27`; metal avg `-0.3428` n `21`; unknown avg `8.2699` n `1227`
- 24h: commodity avg `-0.4801` n `13`; crypto_alt avg `-3.2121` n `240`; crypto_major avg `-4.5598` n `8`; equity avg `-0.7743` n `169`; fx avg `-0.0628` n `6`; index avg `-0.2099` n `27`; metal avg `-0.4154` n `21`; unknown avg `415.4975` n `1014`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0587`, n `668`, weak_sample_signal
