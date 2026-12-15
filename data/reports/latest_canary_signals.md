# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T13:22:38.395816+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0783` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0577` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7099` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0129` n `13`; crypto_alt avg `-0.2228` n `240`; crypto_major avg `0.083` n `8`; equity avg `0.065` n `169`; fx avg `0.0007` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0056` n `21`; unknown avg `0.1482` n `1278`
- 1h: commodity avg `0.0382` n `13`; crypto_alt avg `0.2293` n `240`; crypto_major avg `0.7808` n `8`; equity avg `0.4362` n `169`; fx avg `0.0123` n `6`; index avg `0.0443` n `27`; metal avg `0.0595` n `21`; unknown avg `0.5207` n `1264`
- 4h: commodity avg `0.0307` n `13`; crypto_alt avg `0.7653` n `240`; crypto_major avg `2.109` n `8`; equity avg `0.3991` n `169`; fx avg `0.0415` n `6`; index avg `0.0374` n `27`; metal avg `0.0513` n `21`; unknown avg `0.0342` n `1250`
- 24h: commodity avg `-0.2768` n `13`; crypto_alt avg `-2.7967` n `240`; crypto_major avg `-1.9137` n `8`; equity avg `-0.5194` n `169`; fx avg `0.131` n `6`; index avg `-0.1101` n `27`; metal avg `-0.0857` n `21`; unknown avg `-0.1322` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
