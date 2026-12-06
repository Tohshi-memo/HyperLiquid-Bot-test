# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T16:07:26.283333+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.7324` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.7101` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7482` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0125` n `13`; crypto_alt avg `0.1165` n `240`; crypto_major avg `0.1956` n `8`; equity avg `-0.0001` n `169`; fx avg `-0.0082` n `6`; index avg `0.0045` n `27`; metal avg `0.0023` n `21`; unknown avg `-0.221` n `1239`
- 1h: commodity avg `-0.0055` n `13`; crypto_alt avg `0.8123` n `240`; crypto_major avg `1.0839` n `8`; equity avg `0.0226` n `169`; fx avg `0.001` n `6`; index avg `0.0255` n `27`; metal avg `0.0112` n `21`; unknown avg `2.1868` n `1243`
- 4h: commodity avg `0.0493` n `13`; crypto_alt avg `1.9933` n `240`; crypto_major avg `2.7817` n `8`; equity avg `1.0335` n `169`; fx avg `0.0084` n `6`; index avg `0.148` n `27`; metal avg `0.0716` n `21`; unknown avg `1.9919` n `1255`
- 24h: commodity avg `0.1397` n `13`; crypto_alt avg `9.6173` n `240`; crypto_major avg `10.7936` n `8`; equity avg `2.4489` n `169`; fx avg `0.0365` n `6`; index avg `0.1698` n `27`; metal avg `0.1547` n `21`; unknown avg `74.1564` n `1081`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1301`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1069`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
