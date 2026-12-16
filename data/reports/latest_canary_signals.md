# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T17:22:51.823195+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8951` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7657` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0206` n `13`; crypto_alt avg `-0.2556` n `240`; crypto_major avg `0.0311` n `8`; equity avg `-0.1086` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0209` n `21`; unknown avg `0.2815` n `1281`
- 1h: commodity avg `-0.0357` n `13`; crypto_alt avg `-0.1593` n `240`; crypto_major avg `0.1864` n `8`; equity avg `0.4297` n `169`; fx avg `0.0177` n `6`; index avg `0.0707` n `27`; metal avg `0.062` n `21`; unknown avg `0.3866` n `1267`
- 4h: commodity avg `-0.0243` n `13`; crypto_alt avg `-1.6199` n `240`; crypto_major avg `-1.9114` n `8`; equity avg `-0.6935` n `169`; fx avg `0.0041` n `6`; index avg `-0.0163` n `27`; metal avg `-0.1457` n `21`; unknown avg `-0.8311` n `1255`
- 24h: commodity avg `0.7985` n `13`; crypto_alt avg `-0.8263` n `240`; crypto_major avg `-2.5422` n `8`; equity avg `0.5045` n `169`; fx avg `-0.0251` n `6`; index avg `0.0525` n `27`; metal avg `-0.6458` n `21`; unknown avg `1.8823` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1726`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.16`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0533`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
