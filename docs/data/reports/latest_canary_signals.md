# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T01:22:27.117831+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6616` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0177` n `13`; crypto_alt avg `-0.1659` n `239`; crypto_major avg `-0.0843` n `8`; equity avg `-0.1979` n `168`; fx avg `0.0036` n `6`; index avg `0.0031` n `27`; metal avg `-0.1163` n `21`; unknown avg `0.0576` n `1265`
- 1h: commodity avg `0.0134` n `13`; crypto_alt avg `0.1988` n `239`; crypto_major avg `0.0864` n `8`; equity avg `0.1475` n `168`; fx avg `0.0173` n `6`; index avg `0.0636` n `27`; metal avg `-0.0471` n `21`; unknown avg `164.3582` n `1237`
- 4h: commodity avg `-0.0343` n `13`; crypto_alt avg `1.2039` n `239`; crypto_major avg `1.5093` n `8`; equity avg `0.3615` n `168`; fx avg `0.0153` n `6`; index avg `0.0785` n `27`; metal avg `-0.1523` n `21`; unknown avg `167.3268` n `1217`
- 24h: commodity avg `-0.2339` n `13`; crypto_alt avg `0.8784` n `239`; crypto_major avg `0.4385` n `8`; equity avg `1.9299` n `168`; fx avg `-0.2775` n `6`; index avg `0.2366` n `27`; metal avg `-0.7473` n `21`; unknown avg `101.4338` n `1059`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0502`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.044`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0432`, n `668`, weak_sample_signal
