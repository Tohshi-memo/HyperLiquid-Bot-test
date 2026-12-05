# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T20:37:37.712644+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.0238` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.0111` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.25` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `2.2355` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0036` n `13`; crypto_alt avg `0.0739` n `240`; crypto_major avg `-0.0077` n `8`; equity avg `-0.0085` n `169`; fx avg `0.0014` n `6`; index avg `-0.0068` n `27`; metal avg `0.0048` n `21`; unknown avg `1.4775` n `1259`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `0.8289` n `240`; crypto_major avg `0.6229` n `8`; equity avg `0.2079` n `169`; fx avg `-0.0006` n `6`; index avg `0.0139` n `27`; metal avg `0.0083` n `21`; unknown avg `168.2937` n `1223`
- 4h: commodity avg `0.0397` n `13`; crypto_alt avg `3.3284` n `240`; crypto_major avg `3.0508` n `8`; equity avg `0.8153` n `169`; fx avg `-0.0043` n `6`; index avg `0.0667` n `27`; metal avg `0.027` n `21`; unknown avg `69.4426` n `1171`
- 24h: commodity avg `-0.1275` n `13`; crypto_alt avg `-8.35` n `240`; crypto_major avg `-9.2588` n `8`; equity avg `-0.9324` n `169`; fx avg `-0.0037` n `6`; index avg `-0.0974` n `27`; metal avg `-0.0797` n `21`; unknown avg `247.573` n `1004`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0934`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
