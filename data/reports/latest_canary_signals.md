# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T13:22:26.036434+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-4.7776` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-4.7382` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `4.7307` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-3.5688` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.74` - Polymarket crypto volume is unusually high.
- 1h_commodity_crypto_divergence: score `-2.4349` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-2.4023` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `2.3699` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `0.3244` n `240`; crypto_major avg `0.3795` n `8`; equity avg `-0.2179` n `169`; fx avg `0.0031` n `6`; index avg `-0.0139` n `27`; metal avg `-0.01` n `21`; unknown avg `1.2497` n `1269`
- 1h: commodity avg `-0.0224` n `13`; crypto_alt avg `-2.3742` n `240`; crypto_major avg `-2.4573` n `8`; equity avg `-0.9659` n `169`; fx avg `-0.0077` n `6`; index avg `-0.0874` n `27`; metal avg `-0.055` n `21`; unknown avg `163.3465` n `1255`
- 4h: commodity avg `-0.0478` n `13`; crypto_alt avg `-4.3414` n `240`; crypto_major avg `-4.8254` n `8`; equity avg `-1.2566` n `169`; fx avg `-0.0165` n `6`; index avg `-0.0947` n `27`; metal avg `-0.0872` n `21`; unknown avg `177.725` n `1207`
- 24h: commodity avg `-0.1871` n `13`; crypto_alt avg `-14.7333` n `240`; crypto_major avg `-15.5517` n `8`; equity avg `-3.165` n `169`; fx avg `0.0081` n `6`; index avg `-0.2983` n `27`; metal avg `0.8315` n `21`; unknown avg `187.7901` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
