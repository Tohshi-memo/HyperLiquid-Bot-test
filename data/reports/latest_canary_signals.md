# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T04:22:25.080860+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.589` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0073` n `13`; crypto_alt avg `-0.1689` n `240`; crypto_major avg `-0.299` n `8`; equity avg `-0.0135` n `169`; fx avg `0.0187` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0431` n `21`; unknown avg `-0.0485` n `1255`
- 1h: commodity avg `-0.022` n `13`; crypto_alt avg `-0.1774` n `240`; crypto_major avg `-0.7977` n `8`; equity avg `-0.2754` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0794` n `27`; metal avg `-0.0003` n `21`; unknown avg `165.097` n `1239`
- 4h: commodity avg `-0.1642` n `13`; crypto_alt avg `-1.1723` n `240`; crypto_major avg `-1.9377` n `8`; equity avg `-2.8349` n `169`; fx avg `0.0075` n `6`; index avg `-0.3487` n `27`; metal avg `-0.4852` n `21`; unknown avg `175.8073` n `1227`
- 24h: commodity avg `-0.4606` n `13`; crypto_alt avg `-4.063` n `240`; crypto_major avg `-5.7656` n `8`; equity avg `-1.4709` n `169`; fx avg `-0.0364` n `6`; index avg `-0.298` n `27`; metal avg `-0.4198` n `21`; unknown avg `366.142` n `1012`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
