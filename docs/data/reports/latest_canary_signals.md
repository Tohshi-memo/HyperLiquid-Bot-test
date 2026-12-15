# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T23:22:29.276667+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0445` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.8474` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8106` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1747` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0061` n `13`; crypto_alt avg `-0.5264` n `240`; crypto_major avg `-0.8027` n `8`; equity avg `-0.3098` n `169`; fx avg `0.0006` n `6`; index avg `-0.0536` n `27`; metal avg `-0.0565` n `21`; unknown avg `0.374` n `1278`
- 1h: commodity avg `0.0072` n `13`; crypto_alt avg `-0.6674` n `240`; crypto_major avg `-1.2135` n `8`; equity avg `-0.2396` n `169`; fx avg `0.0029` n `6`; index avg `-0.0388` n `27`; metal avg `-0.0794` n `21`; unknown avg `1.7402` n `1264`
- 4h: commodity avg `0.0172` n `13`; crypto_alt avg `-1.1245` n `240`; crypto_major avg `-2.0273` n `8`; equity avg `-1.085` n `169`; fx avg `-0.0234` n `6`; index avg `-0.1799` n `27`; metal avg `-0.2167` n `21`; unknown avg `2.4915` n `1216`
- 24h: commodity avg `-0.2883` n `13`; crypto_alt avg `-0.5523` n `240`; crypto_major avg `-0.8112` n `8`; equity avg `-1.1042` n `169`; fx avg `0.2295` n `6`; index avg `-0.3131` n `27`; metal avg `0.3333` n `21`; unknown avg `0.5853` n `1129`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1538`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1221`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
