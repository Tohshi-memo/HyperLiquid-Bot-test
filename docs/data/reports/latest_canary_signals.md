# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T14:22:58.276677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.1338` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.39` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.1773` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0405` n `13`; crypto_alt avg `-0.566` n `240`; crypto_major avg `-0.8014` n `8`; equity avg `0.0632` n `169`; fx avg `-0.0087` n `6`; index avg `0.0079` n `27`; metal avg `0.0088` n `21`; unknown avg `0.1748` n `1279`
- 1h: commodity avg `-0.1087` n `13`; crypto_alt avg `-0.6175` n `240`; crypto_major avg `-1.1565` n `8`; equity avg `0.1016` n `169`; fx avg `0.0059` n `6`; index avg `0.0208` n `27`; metal avg `0.0864` n `21`; unknown avg `-0.0884` n `1267`
- 4h: commodity avg `0.387` n `13`; crypto_alt avg `-0.8434` n `240`; crypto_major avg `-1.3238` n `8`; equity avg `0.81` n `169`; fx avg `-0.0901` n `6`; index avg `0.0662` n `27`; metal avg `0.0652` n `21`; unknown avg `3.9948` n `1254`
- 24h: commodity avg `0.407` n `13`; crypto_alt avg `-0.9566` n `240`; crypto_major avg `-2.6374` n `8`; equity avg `1.0562` n `169`; fx avg `0.0004` n `6`; index avg `-0.0293` n `27`; metal avg `-0.2543` n `21`; unknown avg `44.0534` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0608`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
