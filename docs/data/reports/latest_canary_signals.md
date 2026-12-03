# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T11:37:30.750931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.7046` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.4474` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.3733` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.1233` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0884` n `13`; crypto_alt avg `-0.2901` n `240`; crypto_major avg `-0.5123` n `8`; equity avg `-0.6568` n `168`; fx avg `0.0021` n `6`; index avg `-0.066` n `27`; metal avg `-0.1935` n `21`; unknown avg `0.3426` n `1263`
- 1h: commodity avg `-0.1142` n `13`; crypto_alt avg `-0.4522` n `240`; crypto_major avg `-0.9852` n `8`; equity avg `-0.8128` n `168`; fx avg `0.0092` n `6`; index avg `-0.1373` n `27`; metal avg `-0.1337` n `21`; unknown avg `24.3617` n `1253`
- 4h: commodity avg `-0.2575` n `13`; crypto_alt avg `-2.3355` n `240`; crypto_major avg `-3.6308` n `8`; equity avg `-1.5075` n `168`; fx avg `-0.0282` n `6`; index avg `-0.1834` n `27`; metal avg `0.0738` n `21`; unknown avg `294.0941` n `1085`
- 24h: commodity avg `-0.6293` n `13`; crypto_alt avg `-5.5904` n `240`; crypto_major avg `-8.5726` n `8`; equity avg `1.1136` n `168`; fx avg `-0.2816` n `6`; index avg `0.0044` n `27`; metal avg `0.8487` n `21`; unknown avg `166.4636` n `995`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0613`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0522`, n `668`, weak_sample_signal
