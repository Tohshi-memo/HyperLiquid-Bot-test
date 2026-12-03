# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T12:37:28.281385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-5.057` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-4.5747` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `4.5447` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.8807` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2013` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0481` n `13`; crypto_alt avg `0.0346` n `240`; crypto_major avg `-0.407` n `8`; equity avg `-0.013` n `168`; fx avg `-0.0022` n `6`; index avg `0.003` n `27`; metal avg `-0.0234` n `21`; unknown avg `-0.013` n `1267`
- 1h: commodity avg `0.065` n `13`; crypto_alt avg `-0.1352` n `240`; crypto_major avg `-1.1884` n `8`; equity avg `-0.3248` n `168`; fx avg `-0.0184` n `6`; index avg `0.0129` n `27`; metal avg `0.1145` n `21`; unknown avg `19.6578` n `1241`
- 4h: commodity avg `-0.1218` n `13`; crypto_alt avg `-2.6016` n `240`; crypto_major avg `-4.6965` n `8`; equity avg `-1.8158` n `168`; fx avg `-0.0115` n `6`; index avg `-0.1518` n `27`; metal avg `0.3605` n `21`; unknown avg `315.2477` n `1113`
- 24h: commodity avg `-0.6051` n `13`; crypto_alt avg `-6.2763` n `240`; crypto_major avg `-9.9919` n `8`; equity avg `0.2047` n `168`; fx avg `-0.2808` n `6`; index avg `-0.0299` n `27`; metal avg `0.9389` n `21`; unknown avg `266.4852` n `997`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
