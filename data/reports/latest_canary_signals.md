# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T06:52:31.322375+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.3015` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.2422` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.1757` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1078` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0363` n `13`; crypto_alt avg `-0.3297` n `240`; crypto_major avg `-0.6652` n `8`; equity avg `-0.1163` n `169`; fx avg `-0.0287` n `6`; index avg `-0.0061` n `27`; metal avg `0.0054` n `21`; unknown avg `-0.2117` n `1278`
- 1h: commodity avg `0.0125` n `13`; crypto_alt avg `-0.5154` n `240`; crypto_major avg `-0.9287` n `8`; equity avg `0.0366` n `169`; fx avg `0.0066` n `6`; index avg `0.0176` n `27`; metal avg `-0.0821` n `21`; unknown avg `0.3884` n `1240`
- 4h: commodity avg `0.2332` n `13`; crypto_alt avg `-0.8333` n `240`; crypto_major avg `-2.0683` n `8`; equity avg `0.1739` n `169`; fx avg `0.0904` n `6`; index avg `0.0395` n `27`; metal avg `0.1074` n `21`; unknown avg `0.2564` n `1207`
- 24h: commodity avg `-0.3064` n `13`; crypto_alt avg `-5.1873` n `240`; crypto_major avg `-5.6652` n `8`; equity avg `-1.5428` n `169`; fx avg `0.1058` n `6`; index avg `-0.1934` n `27`; metal avg `-0.264` n `21`; unknown avg `260.9603` n `965`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
