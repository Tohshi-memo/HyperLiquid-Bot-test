# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T17:52:45.665199+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.1201` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.0481` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0431` n `13`; crypto_alt avg `0.0747` n `240`; crypto_major avg `0.1602` n `8`; equity avg `-0.2117` n `170`; fx avg `0.0045` n `6`; index avg `-0.0355` n `27`; metal avg `0.0271` n `21`; unknown avg `0.1804` n `1279`
- 1h: commodity avg `0.1364` n `13`; crypto_alt avg `0.3606` n `240`; crypto_major avg `0.0136` n `8`; equity avg `-0.0892` n `170`; fx avg `-0.0111` n `6`; index avg `-0.0296` n `27`; metal avg `0.0369` n `21`; unknown avg `0.032` n `1261`
- 4h: commodity avg `0.2018` n `13`; crypto_alt avg `2.3054` n `240`; crypto_major avg `3.2499` n `8`; equity avg `2.0404` n `170`; fx avg `-0.091` n `6`; index avg `0.1808` n `27`; metal avg `0.1298` n `21`; unknown avg `31.1229` n `1247`
- 24h: commodity avg `0.1441` n `13`; crypto_alt avg `0.0228` n `240`; crypto_major avg `-0.872` n `8`; equity avg `0.6523` n `170`; fx avg `-0.0295` n `6`; index avg `0.075` n `27`; metal avg `-0.3076` n `21`; unknown avg `-1.756` n `1106`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
