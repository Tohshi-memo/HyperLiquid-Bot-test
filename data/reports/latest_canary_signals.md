# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T06:37:32.032351+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.
- polymarket_volume_spike: score `2.95` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0202` n `13`; crypto_alt avg `-0.151` n `240`; crypto_major avg `-0.0139` n `8`; equity avg `-0.038` n `212`; fx avg `-0.0027` n `6`; index avg `-0.0123` n `27`; metal avg `0.0068` n `21`; unknown avg `2.3243` n `1503`
- 1h: commodity avg `0.0814` n `13`; crypto_alt avg `0.2707` n `240`; crypto_major avg `0.2826` n `8`; equity avg `-0.1273` n `212`; fx avg `0.007` n `6`; index avg `-0.0523` n `27`; metal avg `0.0598` n `21`; unknown avg `3.3553` n `1457`
- 4h: commodity avg `0.3864` n `13`; crypto_alt avg `-0.5442` n `240`; crypto_major avg `-0.6139` n `8`; equity avg `-0.6465` n `212`; fx avg `0.0099` n `6`; index avg `-0.067` n `27`; metal avg `0.0135` n `21`; unknown avg `28.6998` n `1431`
- 24h: commodity avg `1.6794` n `13`; crypto_alt avg `-4.0525` n `240`; crypto_major avg `-3.6991` n `8`; equity avg `-1.818` n `212`; fx avg `-0.0189` n `6`; index avg `-0.2635` n `27`; metal avg `-0.1705` n `21`; unknown avg `1.7095` n `1111`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2414`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1523`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1408`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1272`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
