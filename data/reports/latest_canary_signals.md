# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T00:07:26.806799+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5978` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `-0.078` n `240`; crypto_major avg `0.0434` n `8`; equity avg `0.0163` n `168`; fx avg `0.001` n `6`; index avg `0.0076` n `27`; metal avg `-0.0178` n `21`; unknown avg `292.4318` n `1235`
- 1h: commodity avg `-0.0447` n `13`; crypto_alt avg `-0.665` n `240`; crypto_major avg `-0.6033` n `8`; equity avg `-0.3534` n `168`; fx avg `-0.0098` n `6`; index avg `-0.0337` n `27`; metal avg `-0.1692` n `21`; unknown avg `135.0` n `1201`
- 4h: commodity avg `-0.0322` n `13`; crypto_alt avg `-1.0197` n `240`; crypto_major avg `-1.7249` n `8`; equity avg `-1.4552` n `168`; fx avg `-0.0023` n `6`; index avg `-0.1271` n `27`; metal avg `-0.2578` n `21`; unknown avg `7.1757` n `1099`
- 24h: commodity avg `0.1573` n `13`; crypto_alt avg `-0.7891` n `240`; crypto_major avg `-1.8211` n `8`; equity avg `-0.5705` n `168`; fx avg `-0.0509` n `6`; index avg `-0.1396` n `27`; metal avg `0.6715` n `21`; unknown avg `231.348` n `984`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0506`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
