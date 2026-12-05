# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T12:07:28.048751+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.8198` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.7955` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.7872` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.75` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.3255` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1054` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0149` n `13`; crypto_alt avg `0.0215` n `240`; crypto_major avg `-0.4491` n `8`; equity avg `-0.0142` n `169`; fx avg `-0.0017` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.3625` n `1237`
- 1h: commodity avg `-0.0182` n `13`; crypto_alt avg `-0.8668` n `240`; crypto_major avg `-1.105` n `8`; equity avg `-0.0259` n `169`; fx avg `-0.0024` n `6`; index avg `0.0004` n `27`; metal avg `-0.018` n `21`; unknown avg `1.2209` n `1239`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `-2.1886` n `240`; crypto_major avg `-2.8126` n `8`; equity avg `-0.4871` n `169`; fx avg `-0.0152` n `6`; index avg `-0.0254` n `27`; metal avg `-0.0171` n `21`; unknown avg `168.1369` n `1185`
- 24h: commodity avg `-0.1817` n `13`; crypto_alt avg `-12.0175` n `240`; crypto_major avg `-12.4287` n `8`; equity avg `-2.0691` n `169`; fx avg `-0.0035` n `6`; index avg `-0.2074` n `27`; metal avg `0.8604` n `21`; unknown avg `189.1842` n `1069`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
