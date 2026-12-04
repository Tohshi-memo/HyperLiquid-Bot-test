# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T10:37:32.791850+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.6374` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.2663` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0373` n `13`; crypto_alt avg `0.1417` n `240`; crypto_major avg `0.1562` n `8`; equity avg `-0.034` n `169`; fx avg `-0.0033` n `6`; index avg `0.0058` n `27`; metal avg `0.0028` n `21`; unknown avg `0.2468` n `1263`
- 1h: commodity avg `-0.0469` n `13`; crypto_alt avg `0.2754` n `240`; crypto_major avg `0.6955` n `8`; equity avg `0.4712` n `169`; fx avg `-0.0398` n `6`; index avg `0.0483` n `27`; metal avg `0.0195` n `21`; unknown avg `19.1393` n `1251`
- 4h: commodity avg `-0.3795` n `13`; crypto_alt avg `-0.5285` n `240`; crypto_major avg `-1.2169` n `8`; equity avg `0.4205` n `169`; fx avg `-0.0293` n `6`; index avg `0.0494` n `27`; metal avg `0.0574` n `21`; unknown avg `-0.2038` n `1161`
- 24h: commodity avg `-0.6538` n `13`; crypto_alt avg `0.7496` n `240`; crypto_major avg `0.0665` n `8`; equity avg `-0.7725` n `169`; fx avg `-0.0567` n `6`; index avg `-0.2153` n `27`; metal avg `-0.8868` n `21`; unknown avg `159.9362` n `1092`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0675`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
