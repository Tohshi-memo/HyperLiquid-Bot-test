# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T02:37:34.836533+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1688` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.0854` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.0614` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.4505` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0212` n `13`; crypto_alt avg `-0.0929` n `240`; crypto_major avg `-0.1385` n `8`; equity avg `-0.1416` n `170`; fx avg `0.0143` n `6`; index avg `0.0015` n `27`; metal avg `-0.1275` n `21`; unknown avg `0.4399` n `1279`
- 1h: commodity avg `-0.0241` n `13`; crypto_alt avg `-0.9308` n `240`; crypto_major avg `-1.4834` n `8`; equity avg `-0.372` n `170`; fx avg `-0.0313` n `6`; index avg `-0.0329` n `27`; metal avg `-0.2208` n `21`; unknown avg `2.4837` n `1263`
- 4h: commodity avg `-0.0776` n `13`; crypto_alt avg `-1.0934` n `240`; crypto_major avg `-2.2464` n `8`; equity avg `-0.9508` n `170`; fx avg `-0.0101` n `6`; index avg `-0.161` n `27`; metal avg `-0.185` n `21`; unknown avg `2.0239` n `1235`
- 24h: commodity avg `-0.0001` n `13`; crypto_alt avg `2.191` n `240`; crypto_major avg `0.0551` n `8`; equity avg `1.7275` n `170`; fx avg `-0.074` n `6`; index avg `0.1892` n `27`; metal avg `0.1617` n `21`; unknown avg `285.3127` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1753`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1585`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1489`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1471`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
