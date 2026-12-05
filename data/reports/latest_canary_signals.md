# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T19:22:29.165433+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.28` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `-1.6631` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6289` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0101` n `13`; crypto_alt avg `0.1467` n `240`; crypto_major avg `-0.0897` n `8`; equity avg `-0.0105` n `169`; fx avg `0.0` n `6`; index avg `-0.0073` n `27`; metal avg `0.0046` n `21`; unknown avg `1.2385` n `1269`
- 1h: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.9507` n `240`; crypto_major avg `-1.671` n `8`; equity avg `-0.4375` n `169`; fx avg `0.0006` n `6`; index avg `-0.0421` n `27`; metal avg `-0.0079` n `21`; unknown avg `43.9634` n `1255`
- 4h: commodity avg `-0.0074` n `13`; crypto_alt avg `1.352` n `240`; crypto_major avg `0.9845` n `8`; equity avg `0.2725` n `169`; fx avg `0.0058` n `6`; index avg `0.0303` n `27`; metal avg `-0.0054` n `21`; unknown avg `103.5884` n `1195`
- 24h: commodity avg `-0.1786` n `13`; crypto_alt avg `-9.8277` n `240`; crypto_major avg `-10.6849` n `8`; equity avg `-1.8169` n `169`; fx avg `-0.0122` n `6`; index avg `-0.1474` n `27`; metal avg `-0.1673` n `21`; unknown avg `242.9762` n `1025`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
