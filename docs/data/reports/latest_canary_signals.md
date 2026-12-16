# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T00:22:26.738653+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6758` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6651` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0367` n `13`; crypto_alt avg `0.1163` n `240`; crypto_major avg `0.2806` n `8`; equity avg `0.0453` n `169`; fx avg `0.0367` n `6`; index avg `0.0284` n `27`; metal avg `0.0322` n `21`; unknown avg `0.1528` n `1278`
- 1h: commodity avg `-0.0125` n `13`; crypto_alt avg `-0.2007` n `240`; crypto_major avg `-0.1723` n `8`; equity avg `-0.6072` n `169`; fx avg `0.0995` n `6`; index avg `-0.0988` n `27`; metal avg `-0.0557` n `21`; unknown avg `-0.0895` n `1246`
- 4h: commodity avg `0.0131` n `13`; crypto_alt avg `-1.1023` n `240`; crypto_major avg `-1.8926` n `8`; equity avg `-1.2316` n `169`; fx avg `0.0758` n `6`; index avg `-0.2168` n `27`; metal avg `-0.2275` n `21`; unknown avg `1.8316` n `1214`
- 24h: commodity avg `-0.2097` n `13`; crypto_alt avg `-0.2966` n `240`; crypto_major avg `-0.6791` n `8`; equity avg `-1.6499` n `169`; fx avg `0.2934` n `6`; index avg `-0.376` n `27`; metal avg `0.1842` n `21`; unknown avg `44.5684` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1619`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
