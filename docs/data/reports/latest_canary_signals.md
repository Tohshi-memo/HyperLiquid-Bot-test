# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T09:37:36.603161+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.182` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0776` n `13`; crypto_alt avg `-0.1439` n `240`; crypto_major avg `-0.1513` n `8`; equity avg `-0.0995` n `169`; fx avg `0.0119` n `6`; index avg `-0.0099` n `27`; metal avg `0.0136` n `21`; unknown avg `0.1935` n `1272`
- 1h: commodity avg `0.0623` n `13`; crypto_alt avg `-0.7226` n `240`; crypto_major avg `-0.5958` n `8`; equity avg `-0.0633` n `169`; fx avg `0.0395` n `6`; index avg `0.0145` n `27`; metal avg `-0.0517` n `21`; unknown avg `6.0397` n `1258`
- 4h: commodity avg `-0.1` n `13`; crypto_alt avg `-0.7358` n `240`; crypto_major avg `-1.223` n `8`; equity avg `-0.4285` n `169`; fx avg `-0.0181` n `6`; index avg `-0.041` n `27`; metal avg `-0.2755` n `21`; unknown avg `445.5247` n `1128`
- 24h: commodity avg `-0.1871` n `13`; crypto_alt avg `1.0349` n `240`; crypto_major avg `0.1554` n `8`; equity avg `1.8294` n `169`; fx avg `0.0125` n `6`; index avg `0.0741` n `27`; metal avg `-0.1988` n `21`; unknown avg `60.527` n `1068`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0616`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0578`, n `668`, weak_sample_signal
