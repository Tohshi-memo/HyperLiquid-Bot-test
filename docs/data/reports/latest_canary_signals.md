# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T19:07:51.286260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3194` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0049` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0826` n `13`; crypto_alt avg `-0.0446` n `240`; crypto_major avg `0.1477` n `8`; equity avg `-0.0652` n `170`; fx avg `0.0211` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0191` n `21`; unknown avg `-0.3834` n `1259`
- 1h: commodity avg `-0.1026` n `13`; crypto_alt avg `0.0567` n `240`; crypto_major avg `0.439` n `8`; equity avg `0.2257` n `170`; fx avg `0.0106` n `6`; index avg `0.0312` n `27`; metal avg `-0.0229` n `21`; unknown avg `1.3403` n `1259`
- 4h: commodity avg `-0.0793` n `13`; crypto_alt avg `1.7262` n `240`; crypto_major avg `2.2401` n `8`; equity avg `1.4446` n `170`; fx avg `-0.0118` n `6`; index avg `0.1922` n `27`; metal avg `0.2352` n `21`; unknown avg `30.1607` n `1247`
- 24h: commodity avg `0.0102` n `13`; crypto_alt avg `0.2413` n `240`; crypto_major avg `0.0138` n `8`; equity avg `0.8167` n `170`; fx avg `-0.0218` n `6`; index avg `0.1052` n `27`; metal avg `-0.2321` n `21`; unknown avg `-1.8466` n `1109`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
