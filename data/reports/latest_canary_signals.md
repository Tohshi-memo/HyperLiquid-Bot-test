# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T08:52:26.609660+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8881` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7474` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1497` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0044` n `13`; crypto_alt avg `-0.581` n `240`; crypto_major avg `-1.0388` n `8`; equity avg `-0.2906` n `169`; fx avg `-0.0138` n `6`; index avg `-0.0303` n `27`; metal avg `-0.0741` n `21`; unknown avg `12.4927` n `1255`
- 1h: commodity avg `-0.1003` n `13`; crypto_alt avg `-0.4931` n `240`; crypto_major avg `-1.141` n `8`; equity avg `0.0931` n `169`; fx avg `0.0072` n `6`; index avg `0.0087` n `27`; metal avg `0.1269` n `21`; unknown avg `0.7428` n `1173`
- 4h: commodity avg `-0.1902` n `13`; crypto_alt avg `-1.4796` n `240`; crypto_major avg `-2.0147` n `8`; equity avg `-1.1134` n `169`; fx avg `0.0778` n `6`; index avg `-0.1266` n `27`; metal avg `-0.2673` n `21`; unknown avg `0.3042` n `1151`
- 24h: commodity avg `-0.5674` n `13`; crypto_alt avg `-2.8673` n `240`; crypto_major avg `-4.1218` n `8`; equity avg `-2.1598` n `169`; fx avg `-0.0023` n `6`; index avg `-0.3002` n `27`; metal avg `-0.623` n `21`; unknown avg `436.6689` n `970`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0647`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
