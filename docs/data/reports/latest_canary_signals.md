# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T00:37:28.390496+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-7.2125` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-7.2079` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.132` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.8046` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0331` n `13`; crypto_alt avg `-0.5158` n `240`; crypto_major avg `-0.7419` n `8`; equity avg `-0.0373` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0027` n `27`; metal avg `0.0299` n `21`; unknown avg `-0.0227` n `1270`
- 1h: commodity avg `-0.0107` n `13`; crypto_alt avg `0.1817` n `240`; crypto_major avg `-0.0987` n `8`; equity avg `0.0317` n `169`; fx avg `0.0264` n `6`; index avg `-0.0263` n `27`; metal avg `0.0512` n `21`; unknown avg `18.6195` n `1242`
- 4h: commodity avg `-0.0917` n `13`; crypto_alt avg `-8.5478` n `240`; crypto_major avg `-7.3042` n `8`; equity avg `-1.4996` n `169`; fx avg `-0.0196` n `6`; index avg `-0.1722` n `27`; metal avg `-0.0963` n `21`; unknown avg `0.5163` n `1136`
- 24h: commodity avg `-0.8982` n `13`; crypto_alt avg `-13.4505` n `240`; crypto_major avg `-13.3732` n `8`; equity avg `-5.7126` n `169`; fx avg `0.0499` n `6`; index avg `-0.6825` n `27`; metal avg `0.1745` n `21`; unknown avg `9.4974` n `1009`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
